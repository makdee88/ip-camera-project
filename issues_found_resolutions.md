# Issues Found, Root Causes & Permanent Resolutions

During initial deployment, forwarding LAN client traffic through `192.168.29.250` caused severe latency spikes (`1,000+ ms`) and packet timeouts under load. Below is the complete breakdown of each issue discovered and the exact technical fix applied.

---

## Issue 1: Duplicate IPv4 Address on `enp0s31f6` (`.250` and `.83`)

### Symptom
`ip -br a` revealed two IPv4 addresses bound to `enp0s31f6` simultaneously:
```text
enp0s31f6   UP   192.168.29.250/24 192.168.29.83/24
```
Return traffic and ARP responses intermittently selected `.83` instead of `.250`, causing asymmetric routing and dropped sessions.

### Root Cause
The Ubuntu installer's default Netplan YAML file (`dhcp4: true`) remained active alongside NetworkManager's generated YAML file (`90-NM-*.yaml` containing `192.168.29.250/24`), causing both DHCP and static IP assignment to run concurrently on the same interface.

### Resolution
Backed up all conflicting Netplan files, replaced them with a single authoritative static Netplan file (`01-static-gateway.yaml` with `dhcp4: false`), flushed the `.83` lease, and rebooted.
```bash
sudo ip addr del 192.168.29.83/24 dev enp0s31f6 2>/dev/null || true
sudo netplan apply
```

---

## Issue 2: Same-Subnet Hairpin Routing Loops & Strict `rp_filter` Drops

### Symptom
When LAN clients (`192.168.29.x`) sent internet traffic to `192.168.29.250`, latency spiked under load and connections stalled.

### Root Cause
Because the clients (`192.168.29.x`), the Ubuntu gateway (`192.168.29.250`), and the upstream ISP router (`192.168.29.1`) all reside on the **same `/24` subnet and single physical NIC**, packets enter and exit `enp0s31f6` in a hairpin pattern:
1. By default, Linux emits **`ICMP Redirect`** messages telling clients to bypass `192.168.29.250` and talk directly to `192.168.29.1`, causing client route tables to flap.
2. Ubuntu defaults to strict **Reverse Path Filtering (`rp_filter = 1`)**, which inspects incoming/outgoing interface symmetry and drops or delays hairpin-forwarded packets on a single interface.
3. Bulk downloads filled the default NIC transmit queue (`pfifo_fast`), starving small ICMP/Telnet packets (**bufferbloat**).

### Resolution
Applied persistent kernel parameters in `/etc/sysctl.d/98-lan-gateway.conf`:

```bash
cat << 'EOF' | sudo tee /etc/sysctl.d/98-lan-gateway.conf
net.ipv4.ip_forward = 1
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.rp_filter = 0
net.ipv4.conf.default.rp_filter = 0
net.ipv4.conf.enp0s31f6.rp_filter = 0
net.core.default_qdisc = fq_codel
EOF

sudo sysctl -p /etc/sysctl.d/98-lan-gateway.conf
```

* **`send_redirects = 0` / `accept_redirects = 0`:** Eliminates ICMP redirect storms during same-subnet forwarding.
* **`rp_filter = 0`:** Prevents kernel drops on asymmetric hairpin traffic traversing `enp0s31f6`.
* **`net.core.default_qdisc = fq_codel`:** Activates Fair Queueing with Controlled Delay so bulk TCP flows cannot delay latency-sensitive ping or Telnet packets.

---

## Issue 3: Intel `e1000e` NIC Hardware Offload TX Queue Stalls

### Symptom
Even with clean routing rules, forwarding NAT traffic through `enp0s31f6` caused ping latency to jump to `1,000 ms` as soon as traffic ramped up.

### Root Cause
The onboard Intel PCH Ethernet controller (`enp0s31f6`, using the `e1000e` driver) suffers from known hardware/driver TX queue stalls when forwarding and masquerading packets between a `1500` MTU Ethernet interface and a `1280` MTU virtual tunnel (`tailscale0`) with **TSO (TCP Segmentation Offload)**, **GSO (Generic Segmentation Offload)**, and **GRO (Generic Receive Offload)** enabled.

### Resolution
Disabled segmentation offloading via `ethtool` and created a `systemd` unit (`e1000e-fix.service`) to re-apply the settings automatically on every boot:

```bash
sudo apt update && sudo apt install -y ethtool
sudo ethtool -K enp0s31f6 tso off gso off gro off

cat << 'EOF' | sudo tee /etc/systemd/system/e1000e-fix.service
[Unit]
Description=Disable Intel e1000e Offloading on enp0s31f6
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/sbin/ethtool -K enp0s31f6 tso off gso off gro off
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable --now e1000e-fix.service
```

---

## Issue 4: Tailscale Policy Table (`table 52`) Route Overlap

### Symptom
If another node on the tailnet advertises `192.168.29.0/24`, Tailscale's policy routing table (`table 52`, evaluated at `priority 5270`) can intercept local LAN packets before Linux's `main` routing table (`192.168.29.0/24 dev enp0s31f6`) is consulted.

### Resolution
Pin local `192.168.29.0/24` lookups to the `main` table at `priority 5000` (ahead of Tailscale's `5270`):
```bash
sudo ip rule add to 192.168.29.0/24 table main priority 5000
```