# Initial Setup & Base Configuration (`ktw-home-srv`)

This guide covers the baseline configuration required to turn Ubuntu 24.04 into a static-IP gateway, Tailscale subnet router, and `xrdp` remote desktop host.

---

## 1. Static IP Configuration (Netplan)

Ensure only a single Netplan configuration manages `enp0s31f6` with DHCP disabled.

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
sudo netplan apply
```

* **Reason:** Prevents dual DHCP/static IP assignment on the same NIC and establishes a single deterministic default route through `192.168.29.1`.

---

## 2. Tailscale Installation & Subnet Routing

Install Tailscale, accept advertised routes from remote sites (`192.168.1.0/24` and `192.168.10.0/24`), and optionally advertise the local `192.168.29.0/24` subnet.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --accept-routes --advertise-routes=192.168.29.0/24
```

*(Approve `192.168.29.0/24` in the Tailscale Admin Console under **Machines $\rightarrow$ Edit route settings**).*

* **Reason:** `--accept-routes` populates Linux policy routing `table 52` with routes to `192.168.1.0/24` and `192.168.10.0/24` over `tailscale0`, enabling LAN clients to reach remote subnets without installing Tailscale locally on every client.

---

## 3. Loop-Safe `iptables` Forwarding, NAT & MSS Clamping

Install `iptables-persistent` and configure stateful forwarding, Path MTU clamping, and targeted SNAT (`MASQUERADE`) rules.

```bash
sudo apt update && sudo apt install -y iptables-persistent

# 1. Clear existing FORWARD and NAT POSTROUTING chains
sudo iptables -F FORWARD
sudo iptables -t nat -F POSTROUTING
sudo iptables -t mangle -F FORWARD

# 2. Allow LAN forwarding in both directions
sudo iptables -A FORWARD -s 192.168.29.0/24 -j ACCEPT
sudo iptables -A FORWARD -d 192.168.29.0/24 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

# 3. Clamp TCP MSS to Path MTU for Tailscale (MTU 1280) compatibility
sudo iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu

# 4. Loop-safe NAT: Masquerade outbound Internet (!192.168.29.0/24) and Tailscale traffic
sudo iptables -t nat -A POSTROUTING -s 192.168.29.0/24 ! -d 192.168.29.0/24 -o enp0s31f6 -j MASQUERADE
sudo iptables -t nat -A POSTROUTING -s 192.168.29.0/24 -o tailscale0 -j MASQUERADE

# 5. Persist rules across reboots
sudo netfilter-persistent save
```

* **`! -d 192.168.29.0/24 -o enp0s31f6 -j MASQUERADE`:** Translates LAN client source IPs to `192.168.29.250` **only** when traffic leaves the local subnet toward the internet (`192.168.29.1`). Excluding `192.168.29.0/24` prevents intra-LAN traffic from being re-NATed into a hairpin loop.
* **`-o tailscale0 -j MASQUERADE`:** Translates LAN client source IPs to `ktw-home-srv`'s Tailscale IP (`100.118.251.84`) so remote routers in `192.168.1.0/24` and `192.168.10.0/24` return replies cleanly without requiring return static routes to `192.168.29.0/24`.
* **`TCPMSS --clamp-mss-to-pmtu`:** Adjusts TCP SYN Maximum Segment Size from `1460` bytes (`MTU 1500`) down to `1240` bytes (`MTU 1280`) when entering `tailscale0`, preventing silent fragmentation stalls on Telnet and HTTP connections.

---

## 4. Remote Desktop Setup (`xrdp` over Xorg)

Legacy VNC suffers from poor frame rates and clipboard/display lag on Linux. `xrdp` provides native Microsoft RDP compatibility on TCP port `3389`.

```bash
sudo apt install -y xrdp
sudo adduser xrdp ssl-cert
sudo systemctl enable --now xrdp
```

* **Usage Note:** When logging into the physical Ubuntu desktop console, click the bottom-right gear icon and select **Ubuntu on Xorg** instead of Wayland so unattended remote RDP sessions connect cleanly without black-screen session locks.