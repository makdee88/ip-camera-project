# Ubuntu 24.04 Single-NIC LAN Gateway & Tailscale Subnet Router (`ktw-home-srv`)

## Overview
This repository documents the architecture, setup, and root-cause fixes for configuring `ktw-home-srv` (`192.168.29.250`) as a single-NIC LAN gateway and Tailscale subnet router on **Ubuntu 24.04 LTS**.

It enables local LAN clients on `192.168.29.0/24` to route both general internet traffic and Telnet/TCP traffic to remote Tailscale subnets (`192.168.1.0/24` and `192.168.10.0/24`) through `192.168.29.250`—without requiring Tailscale installed on individual client devices or static route support on the ISP router (`192.168.29.1`).

---

## Repository Structure

| File | Description |
| :--- | :--- |
| **`README.md`** | Topology overview, hardware/network parameters, and repository guide (this file). |
| **`01-initial-setup.md`** | Static Netplan networking, kernel IP forwarding, Tailscale subnet routing, `iptables` NAT/MSS clamping, and `xrdp` remote desktop setup. |
| **`02-troubleshooting-and-fixes.md`** | Root-cause analysis and fixes for dual-IP DHCP conflicts, same-subnet hairpin loops, Intel `e1000e` NIC offload stalls, and Docker `FORWARD` chain drops. |
| **`03-verification-and-maintenance.md`** | Post-reboot health checks, split-ping latency diagnostics, client routing options, and Docker compatibility procedures. |

---

## Network Architecture & Parameters

* **Gateway Host:** `ktw-home-srv` (Ubuntu 24.04 LTS)
* **Network Interface:** `enp0s31f6` (Intel PCH Gigabit Ethernet, `e1000e` driver, `1000Mb/s Full`)
* **Local LAN Subnet:** `192.168.29.0/24`
* **Upstream ISP Router:** `192.168.29.1`
* **Gateway Static IP:** `192.168.29.250/24`
* **Remote Tailscale Subnets:** `192.168.1.0/24`, `192.168.10.0/24` (via `tailscale0`, `100.118.251.84`)
* **Remote Management:** `xrdp` on TCP port `3389` (Xorg session)

```text
[LAN Clients: 192.168.29.x]
   │  (Default Gateway: 192.168.29.250)
   ▼
[ktw-home-srv: 192.168.29.250] ──(tailscale0: MTU 1280)──► Remote Subnets (192.168.1.0/24, 192.168.10.0/24)
   │  (enp0s31f6: Hairpin SNAT / !192.168.29.0/24)
   ▼
[ISP Router: 192.168.29.1] ──────────────────────────────► Internet (WAN)

```
## Refer Next
| [`overview_network_architecture.md`](overview_network_architecture.md) | Overview of the implementation. |
