# `ktw-home-srv` — Ubuntu 24.04 LAN Gateway, Tailscale Subnet Router & Remote Desktop

This repository documents the architecture, setup, and network troubleshooting resolutions for `ktw-home-srv` (`192.168.29.250`), an Ubuntu 24.04 LTS host serving as a local LAN gateway, Tailscale multi-subnet router, and remote desktop workstation.

## 1. Repository Structure

| File | Description |
| :--- | :--- |
| [`README.md`](README.md) | System overview, network topology, and client routing options. |
| [`01-initial-setup.md`](01-initial-setup.md) | Static Netplan IP configuration, Tailscale subnet routing, `iptables` NAT, and `xrdp` remote desktop setup. |
| [`02-troubleshooting-and-fixes.md`](02-troubleshooting-and-fixes.md) | Detailed root-cause analysis and permanent resolutions for duplicate IPs, single-NIC hairpinning, and Intel `e1000e` latency spikes. |
| [`03-verification-and-maintenance.md`](03-verification-and-maintenance.md) | Health-check commands, split-ping diagnostics, and Docker `FORWARD` chain compatibility notes. |

---

## 2. Network Topology & Specifications

* **Hostname:** `ktw-home-srv`
* **OS:** Ubuntu 24.04 LTS
* **Network Interface:** Intel PCH Gigabit Ethernet (`enp0s31f6`, PCI `00:1f.6`, `e1000e` kernel driver)
* **Local LAN Subnet:** `192.168.29.0/24`
* **Upstream ISP Router:** `192.168.29.1` *(consumer ONT without static route support)*
* **Gateway Static IP:** `192.168.29.250/24`
* **Remote Tailscale Subnets:** `192.168.1.0/24` and `192.168.10.0/24` (via `tailscale0`)
* **Remote Desktop:** `xrdp` on TCP port `3389` (Xorg session)

### Traffic Flow Architecture
```text
[LAN Clients: 192.168.29.x]
       │
       ▼ (Default Gateway: 192.168.29.250)
[ktw-home-srv: 192.168.29.250]
       ├──► Internet Traffic (!192.168.29.0/24) ──► SNAT (enp0s31f6) ──► [ISP Router: 192.168.29.1] ──► WAN
       └──► Remote Subnets (192.168.1.0/24, 192.168.10.0/24) ──► SNAT (tailscale0) ──► [Tailscale Tunnel]
```

---

## 3. Client Configuration Options

### Option A: Full Gateway Mode (Internet + Remote Subnets via `192.168.29.250`)
Configure LAN clients (or DHCP settings) with:
* **Default Gateway:** `192.168.29.250`
* **DNS Servers:** `1.1.1.1`, `8.8.8.8`

### Option B: Split-Route Mode (Direct ISP Internet + Tailscale Subnets via `192.168.29.250`)
If the upstream ISP ONT (`192.168.29.1`) throttles double-NAT internet sessions from a single LAN MAC, keep `192.168.29.1` as the client's Default Gateway and add persistent routes only for the two remote Tailscale subnets on Windows clients:
```cmd
route -p add 192.168.1.0 mask 255.255.255.0 192.168.29.250
route -p add 192.168.10.0 mask 255.255.255.0 192.168.29.250
```