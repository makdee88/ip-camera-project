# Ubuntu 24.04 Single-NIC LAN Gateway & Tailscale Subnet Router (`ktw-home-srv`)

## 1. Network Topology & Objective
* **Gateway Host:** `ktw-home-srv` (Ubuntu 24.04 LTS, Intel PCH Ethernet `enp0s31f6` / `e1000e` driver)
* **Local LAN Subnet:** `192.168.29.0/24`
* **Upstream ISP Router:** `192.168.29.1` (no static route support)
* **Gateway Static IP:** `192.168.29.250/24`
* **Remote Tailscale Subnets:** `192.168.1.0/24` and `192.168.10.0/24` (via `tailscale0`)
* **Remote Management:** `xrdp` over port `3389` (Xorg session, replacing legacy VNC)

**Goal:** Allow LAN clients on `192.168.29.0/24` to use `192.168.29.250` as their default gateway for both general internet access and Telnet/TCP connectivity to `192.168.1.0/24` and `192.168.10.0/24`, without requiring Tailscale installed on individual client machines.

---

## 2. Root Causes Identified & Resolved

| Issue | Symptom | Root Cause | Fix Applied |
|---|---|---|---|
| **Dual IP on `enp0s31f6`** | Asymmetric routing and intermittent packet drops | Installer Netplan file ran `dhcp4: true` (`.83`) alongside NetworkManager static IP (`.250`). | Replaced conflicting YAML files with a single static Netplan config (`dhcp4: false`). |
| **Same-Subnet Hairpin Loop** | High latency spikes under traffic load | Packets enter and exit the same interface (`enp0s31f6` $\leftrightarrow$ `192.168.29.1`), triggering `ICMP Redirect` floods, strict reverse-path drops (`rp_filter=1`), and re-NAT loops. | Disabled `send_redirects`/`accept_redirects`, set `rp_filter=0`, and excluded `192.168.29.0/24` from outbound `MASQUERADE`. |
| **Intel `e1000e` TX Stalls** | Latency climbs to 1,000+ ms when forwarding traffic | Linux `e1000e` NIC segmentation offloading (`TSO`/`GSO`/`GRO`) stalls hardware TX queues during NAT forwarding. | Disabled `tso`, `gso`, and `gro` via `ethtool` and persisted with a `systemd` unit. |
| **MTU Mismatch on Tailscale** | TCP/Telnet sessions hang after handshake | LAN clients send `MTU 1500` packets into `tailscale0` (`MTU 1280`), causing silent fragmentation drops. | Added `TCPMSS --clamp-mss-to-pmtu` in the `mangle` `FORWARD` chain. |
| **Docker `FORWARD` Block** | Installing Docker breaks LAN gateway forwarding | Docker sets the default `iptables` `FORWARD` chain policy to `DROP`. | Explicitly permitted `192.168.29.0/24` in the `DOCKER-USER` chain. |

---

## 3. Step-by-Step Configuration & Command Rationale

### Step 1: Single Static IP Configuration (Netplan)
Remove duplicate DHCP leases so only `192.168.29.250/24` is bound to `enp0s31f6`.

```bash
sudo mkdir -p /root/netplan-backup
sudo mv /etc/netplan/*.yaml /root/netplan-backup/

cat << 'EOF' | sudo tee /etc/netplan/01-static-gateway.yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp0s31f6:
      match:
        macaddress: 6c:4b:90:97:fc:98
      set-name: enp0s31f6
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.29.250/24
      routes:
        - to: default
          via: 192.168.29.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
EOF

sudo chmod 600 /etc/netplan/01-static-gateway.yaml
sudo ip addr del 192.168.29.83/24 dev enp0s31f6 2>/dev/null || true
sudo netplan apply
