# Home Infrastructure Runbook: Ubuntu LAN Gateway, Tailscale Subnet Router, VIGI NVR & Frigate on Proxmox LXC

This document provides a complete, sanitized reference for the multi-site network and surveillance infrastructure, covering:
1. **Ubuntu 24.04 Single-NIC LAN Gateway & Tailscale Subnet Router (`ktw-home-srv`)**
2. **Network Troubleshooting & Root-Cause Resolutions**
3. **TP-Link VIGI NVR & Multi-Channel DVR Integration**
4. **Frigate NVR Deployment on Proxmox VE (LXC) with `go2rtc`**

---

## 1. Network Topology & Architecture

```text
                         ┌──────────────────────────────────────────┐
                         │     Remote Subnets (via Tailscale)       │
                         │  - 192.168.1.0/24 (DVR: <DVR_IP>:554)    │
                         │  - 192.168.10.0/24                       │
                         └────────────────────▲─────────────────────┘
                                              │ (tailscale0: MTU 1280)
┌───────────────────────────┐    ┌────────────┴─────────────────────┐    ┌────────────────────────┐
│ Local LAN Clients         ├───►│ Ubuntu 24.04 Gateway             ├───►│ Upstream ISP Router    │
│ 192.168.29.x              │    │ Host: ktw-home-srv               │    │ <ISP_GATEWAY_IP>       │
│ GW: <UBUNTU_GATEWAY_IP>   │    │ IP: <UBUNTU_GATEWAY_IP>/24       │    │ (No static routes)     │
└───────────────────────────┘    │ NIC: enp0s31f6 (Intel e1000e)    │    └────────────────────────┘
                                 └──────────────────────────────────┘
                                                  │
                         ┌────────────────────────┴────────────────────────┐
                         │           Local Surveillance Network            │
                         │  - TP-Link VIGI NVR (<VIGI_NVR_IP>:554)         │
                         │  - Proxmox Frigate LXC (<FRIGATE_LXC_IP>:5000)  │
                         └─────────────────────────────────────────────────┘
```

### Component Summary
* **Gateway Host:** `ktw-home-srv` (Ubuntu 24.04 LTS, Intel PCH Gigabit Ethernet `enp0s31f6`, `e1000e` driver)
* **Local LAN Subnet:** `192.168.29.0/24`
* **Gateway Static IP:** `<UBUNTU_GATEWAY_IP>/24` (e.g., `192.168.29.250`)
* **Upstream ISP Router:** `<ISP_GATEWAY_IP>` (e.g., `192.168.29.1`)
* **Remote Tailscale Subnets:** `192.168.1.0/24` and `192.168.10.0/24`
* **Remote Desktop Management:** `xrdp` on TCP port `3389` (Xorg session)
* **Surveillance Stack:** TP-Link VIGI NVR + Multi-Channel Dahua/CP Plus DVR (`<DVR_IP>`) + Frigate NVR in a Proxmox VE LXC container

---

## 2. Ubuntu 24.04 Gateway Initial Setup

### 2.1 Single Static IP Configuration (Netplan)
Remove conflicting installer DHCP Netplan files so only a single authoritative static configuration manages `enp0s31f6`.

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
        macaddress: <NIC_MAC_ADDRESS>
      set-name: enp0s31f6
      dhcp4: false
      dhcp6: false
      addresses:
        - <UBUNTU_GATEWAY_IP>/24
      routes:
        - to: default
          via: <ISP_GATEWAY_IP>
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
EOF

sudo chmod 600 /etc/netplan/01-static-gateway.yaml
sudo netplan apply
```

* **Rationale:** Prevents `systemd-networkd` and NetworkManager from assigning two IPv4 addresses on the same `/24` subnet, ensuring deterministic source IP selection and a single default route.

---

### 2.2 Kernel Forwarding, Anti-Redirect & Queue Tuning
Configure Linux kernel parameters for single-interface hairpin routing:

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

* **`net.ipv4.ip_forward = 1`:** Enables kernel packet routing between interfaces (`enp0s31f6` $\leftrightarrow$ `enp0s31f6` and `enp0s31f6` $\leftrightarrow$ `tailscale0`).
* **`send_redirects = 0` / `accept_redirects = 0`:** Stops the kernel from emitting `ICMP Redirect` packets when forwarding traffic back out the same subnet, preventing routing table thrashing on LAN clients.
* **`rp_filter = 0`:** Disables strict Reverse Path Filtering so asymmetric hairpin packets entering and leaving `enp0s31f6` are not dropped by the kernel.
* **`net.core.default_qdisc = fq_codel`:** Enables Fair Queueing with Controlled Delay to mitigate bufferbloat and keep latency-sensitive traffic responsive under load.

---

### 2.3 Disable Intel `e1000e` Hardware Offloading
Prevent hardware segmentation offload TX queue stalls on the onboard Intel NIC:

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

* **Rationale:** On Intel `e1000e` NICs, forwarding NAT packets between a `1500` MTU Ethernet interface and a `1280` MTU Tailscale tunnel with `TSO`/`GSO`/`GRO` enabled causes hardware TX ring stalls and severe latency spikes.

---

### 2.4 Tailscale Subnet Routing & `iptables` NAT / MSS Clamping

```bash
# 1. Install and connect Tailscale
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --accept-routes --advertise-routes=192.168.29.0/24

# 2. Pin local subnet lookups ahead of Tailscale's policy table (priority 5270)
sudo ip rule add to 192.168.29.0/24 table main priority 5000

# 3. Configure loop-safe NAT, forwarding, and Path MTU clamping
sudo apt install -y iptables-persistent

sudo iptables -F FORWARD
sudo iptables -t nat -F POSTROUTING
sudo iptables -t mangle -F FORWARD

sudo iptables -A FORWARD -s 192.168.29.0/24 -j ACCEPT
sudo iptables -A FORWARD -d 192.168.29.0/24 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

# Clamp TCP MSS to Path MTU for Tailscale (MTU 1280) compatibility
sudo iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu

# Masquerade outbound Internet (!192.168.29.0/24) and Tailscale traffic
sudo iptables -t nat -A POSTROUTING -s 192.168.29.0/24 ! -d 192.168.29.0/24 -o enp0s31f6 -j MASQUERADE
sudo iptables -t nat -A POSTROUTING -s 192.168.29.0/24 -o tailscale0 -j MASQUERADE

sudo netfilter-persistent save
```

* **Docker Compatibility Note:** If Docker Engine is installed on the gateway host, preserve LAN forwarding across Docker's `FORWARD DROP` policy:
  ```bash
  sudo iptables -I DOCKER-USER -s 192.168.29.0/24 -j ACCEPT
  sudo iptables -I DOCKER-USER -d 192.168.29.0/24 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
  sudo netfilter-persistent save
  ```

---

### 2.5 Remote Desktop Setup (`xrdp` over Xorg)

```bash
sudo apt install -y xrdp
sudo adduser xrdp ssl-cert
sudo systemctl enable --now xrdp
```

* **Usage Note:** Select **Ubuntu on Xorg** at the local desktop login screen so unattended RDP sessions on port `3389` connect cleanly without Wayland display locks.

---

## 3. Troubleshooting Log & Root-Cause Resolutions

| Issue | Symptom | Root Cause | Permanent Fix |
| :--- | :--- | :--- | :--- |
| **Dual IPv4 on `enp0s31f6`** | Both `.250/24` and a DHCP lease (`.83/24`) appeared on `enp0s31f6`, causing asymmetric routing drops. | Default installer Netplan file (`dhcp4: true`) ran alongside NetworkManager's static config. | Consolidated into a single static Netplan file (`dhcp4: false`), flushed the secondary IP, and rebooted. |
| **1,000 ms Latency Spikes Under Load** | Ping times jumped to `1,000+ ms` when LAN clients routed traffic through the gateway. | 1. Intel `e1000e` `TSO`/`GSO`/`GRO` TX stalls.<br>2. Single-NIC hairpin `ICMP Redirect` floods and strict `rp_filter=1` packet drops.<br>3. ISP ONT throttling double-NAT sessions. | Disabled `e1000e` offloading via `systemd`, disabled redirects, set `rp_filter=0`, enabled `fq_codel`, and provided client split-route option (`route -p add` for `192.168.1.0/24` & `192.168.10.0/24`). |
| **VIGI NVR "Not Certified" Error** | Adding Dahua/CP Plus DVR RTSP URLs failed with `Not Certified`. | Frigate-style embedded credentials (`user:pass@`) and `#transport=tcp` suffixes broke VIGI's URL builder; VIGI requires separate credential fields and `admin` authentication. | Stripped `user:pass@` and `#transport=tcp`, set `Transfer Protocol: TCP`, used path `cam/realmonitor?channel=<N>&subtype=0`, and set VIGI NVR gateway to `<UBUNTU_GATEWAY_IP>`. |
| **VIGI NVR Multi-Channel Overwrite** | Adding Channel 1 and Channel 2 from the same DVR IP showed Channel 1's feed on both slots. | TP-Link VIGI NVRs index devices internally by `IP:Port` (`<DVR_IP>:554`), reusing the first stream across identical `IP:Port` entries. | Mapped distinct `DNAT` ports (`5541`, `5542`...) on `<UBUNTU_GATEWAY_IP>` to `<DVR_IP>:554` (or restreamed via `go2rtc`). |
| **Frigate Camera Missing from UI** | New camera entry did not appear in **All Cameras** or `camera_groups`. | Misaligned YAML list indentation (`- path:`, `- record`, `- detect`) and stale LXC service state. | Corrected 2-space YAML indentation and rebooted the Frigate LXC container (`pct reboot <CTID>`). |

---

## 4. TP-Link VIGI NVR & DVR Integration

### 4.1 Adding Multi-Channel DVR Feeds to VIGI NVR
1. On the VIGI NVR, verify **Settings → Network → Connection → Default Gateway** is set to `<UBUNTU_GATEWAY_IP>`.
2. If pulling multiple channels from a single DVR IP (`<DVR_IP>`), create distinct port forwards on the gateway so the VIGI NVR sees unique `IP:Port` pairs:
   ```bash
   for ch in 1 2 3 4; do
     sudo iptables -t nat -A PREROUTING -s 192.168.29.0/24 -d <UBUNTU_GATEWAY_IP> -p tcp --dport 554${ch} -j DNAT --to-destination <DVR_IP>:554
   done
   sudo netfilter-persistent save
   ```
3. In VIGI NVR **Settings → Camera → Device Access → Add Manually → Manage RTSP**, create one profile per channel:
   * **Transfer Protocol:** `TCP` | **Port:** `5541` (Ch 1), `5542` (Ch 2), etc.
   * **Main Stream Path:** `cam/realmonitor?channel=<N>&subtype=0`
   * **Sub Stream Path:** `cam/realmonitor?channel=<N>&subtype=1`
   * **Username / Password:** Enter in the NVR's credential fields (do **not** embed in the URL).
4. Ensure **Smart Codec (`H.264+` / `H.265+`)** is disabled on the source DVR (use standard **H.264** or **H.265**).

### 4.2 Streaming VIGI NVR Channels Out to Frigate
* TP-Link VIGI NVRs expose an internal RTSP server on **TCP port `554` by default** (no UPnP required).
* **RTSP Stream Format:**
  * **Main Stream:** `rtsp://<VIGI_USER>:<VIGI_PASSWORD>@<VIGI_NVR_IP>:554/live/<CHANNEL>/1/avm#transport=tcp`
  * **Sub Stream:** `rtsp://<VIGI_USER>:<VIGI_PASSWORD>@<VIGI_NVR_IP>:554/live/<CHANNEL>/2/avm#transport=tcp`

---

## 5. Frigate NVR on Proxmox VE (LXC)

### 5.1 Deployment Overview
* Deployed Frigate inside a **Proxmox VE LXC container** using the Proxmox VE Helper-Scripts (`frigate.sh`).
* Configured built-in **`go2rtc`** (`127.0.0.1:8554`) to maintain single TCP RTSP pulls from each camera/NVR and serve local loopback feeds to Frigate's `record` and `detect` pipelines.

### 5.2 Sanitized Configuration (`/config/config.yml`)

```yaml
mqtt:
  enabled: false

go2rtc:
  streams:
    # TP-Link VIGI NVR Streams (Channel 1)
    vigi_ch1_main:
      - rtsp://<VIGI_USER>:<VIGI_PASSWORD>@<VIGI_NVR_IP>:554/live/1/1/avm#transport=tcp
    vigi_ch1_sub:
      - rtsp://<VIGI_USER>:<VIGI_PASSWORD>@<VIGI_NVR_IP>:554/live/1/2/avm#transport=tcp

    # Additional Site Streams
    home_display_camera:
      - rtsp://<CAM_USER>:<CAM_PASSWORD>@<CAM_IP_1>:554/stream1#transport=tcp
    home_entry_camera:
      - rtsp://<CAM_USER>:<CAM_PASSWORD>@<CAM_IP_2>:554/stream1#transport=tcp
    katwa_ground_floor:
      - rtsp://<CAM_USER>:<CAM_PASSWORD>@<CAM_IP_3>:554/stream1#transport=tcp
    katwa_home_stairs:
      - rtsp://<CAM_USER>:<CAM_PASSWORD>@<CAM_IP_4>:554/stream1#transport=tcp

cameras:
  smhome_vigi_cam1:
    enabled: true
    friendly_name: Katwa Home VIGI
    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/vigi_ch1_main
          roles:
            - record
        - path: rtsp://127.0.0.1:8554/vigi_ch1_sub
          roles:
            - detect

  home_display_camera:
    enabled: true
    friendly_name: Home Display Camera
    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/home_display_camera
          roles:
            - record
            - detect

  home_entry_camera:
    enabled: true
    friendly_name: Home Entry Camera
    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/home_entry_camera
          roles:
            - record
            - detect

  katwa_ground_floor:
    enabled: true
    friendly_name: Katwa Ground Floor
    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/katwa_ground_floor
          roles:
            - record
            - detect

  katwa_home_stairs:
    enabled: true
    friendly_name: Katwa Home Stairs
    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/katwa_home_stairs
          roles:
            - record
            - detect

camera_groups:
  Stockholm_Home:
    order: 1
    icon: LuHouse
    cameras:
      - home_display_camera
      - home_entry_camera
  Katwa_Home:
    order: 2
    icon: LuHousePlus
    cameras:
      - katwa_ground_floor
      - katwa_home_stairs
      - smhome_vigi_cam1
```

---

## 6. Verification & Maintenance Checklist

### Gateway Health Checks (`ktw-home-srv`)
```bash
# 1. Verify single IPv4 address and 1000Mb/s Full duplex link
ip -br a
ethtool enp0s31f6 | grep -E "Speed:|Duplex:|Link detected:"

# 2. Verify offload service and kernel sysctls
systemctl is-active e1000e-fix.service
sysctl net.ipv4.ip_forward net.ipv4.conf.all.send_redirects net.ipv4.conf.enp0s31f6.rp_filter

# 3. Verify NAT counters and Tailscale routes
sudo iptables -t nat -L POSTROUTING -v -n
ip route show table 52
```

### Frigate LXC Health Checks
```bash
# 1. Confirm RTSP connectivity to VIGI NVR
nc -zv <VIGI_NVR_IP> 554

# 2. Verify loaded cameras and groups in Frigate's running API
curl -s http://127.0.0.1:5000/api/config | python3 -c "import sys, json; d=json.load(sys.stdin); print('Cameras:', list(d.get('cameras', {}).keys())); print('Groups:', list(d.get('camera_groups', {}).keys()))"

# 3. Reboot Frigate LXC from Proxmox host after major config changes
pct reboot <CTID>
```