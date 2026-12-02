# Verification, Diagnostics & Maintenance Runbook

Use this checklist after reboots, kernel updates, or service installations (such as Docker) to verify that `ktw-home-srv` is operating cleanly.

---

## 1. Host Health Check Commands

Run these commands on `ktw-home-srv` to verify interface state, kernel sysctls, `e1000e` offload flags, and NAT counters:

```bash
# 1. Confirm single IPv4 address (192.168.29.250/24) and active tailscale0
ip -br a

# 2. Confirm 1000Mb/s Full duplex link and zero TX errors
ethtool enp0s31f6 | grep -E "Speed:|Duplex:|Link detected:"
ip -s link show enp0s31f6

# 3. Confirm e1000e offload service is active and TSO/GSO/GRO are off
systemctl is-active e1000e-fix.service
ethtool -k enp0s31f6 | grep -E "tcp-segmentation-offload:|generic-segmentation-offload:|generic-receive-offload:"

# 4. Confirm kernel forwarding, anti-redirect, and rp_filter settings
sysctl net.ipv4.ip_forward net.ipv4.conf.all.send_redirects net.ipv4.conf.enp0s31f6.rp_filter net.core.default_qdisc

# 5. Confirm NAT MASQUERADE packet counters and Tailscale routes
sudo iptables -t nat -L POSTROUTING -v -n
ip route show table 52
```

---

## 2. Client-Side Split-Ping Diagnostic

If latency spikes ever occur on a LAN client configured with gateway `192.168.29.250`, run three simultaneous ping tests from that client while generating traffic to isolate the exact bottleneck hop:

1. `ping -t 192.168.29.250` *(Client $\rightarrow$ Ubuntu Gateway)*
2. `ping -t 192.168.29.1` *(Client $\rightarrow$ Ubuntu Gateway $\rightarrow$ ISP Router)*
3. `ping -t 8.8.8.8` *(Client $\rightarrow$ Ubuntu Gateway $\rightarrow$ ISP Router $\rightarrow$ Internet)*

| Hop That Spikes First | Bottleneck Location | Action |
| :--- | :--- | :--- |
| **`192.168.29.250`** | Local switch port, Ethernet cable, Wi-Fi link, or `enp0s31f6` | Check `ethtool enp0s31f6` link speed (`1000Mb/s`) and `e1000e-fix.service`. |
| **`192.168.29.1`** | ISP ONT throttling double-NAT sessions from a single LAN MAC | Switch clients to **Option B (Split-Route Mode)** in [`README.md`](README.md), or add a USB 3.0 Gigabit Ethernet adapter to separate WAN and LAN interfaces. |
| **`8.8.8.8` only** | Upstream ISP WAN bandwidth saturation | Normal WAN congestion; internal LAN gateway and Tailscale routing are healthy. |

---

## 3. Docker Installation Compatibility Note

When Docker Engine is installed on Ubuntu, Docker automatically sets the default `iptables` `FORWARD` chain policy to **`DROP`**, which will block LAN clients from routing through `192.168.29.250` unless explicitly allowed in the `DOCKER-USER` chain.

Immediately after installing Docker, run:

```bash
sudo iptables -I DOCKER-USER -s 192.168.29.0/24 -j ACCEPT
sudo iptables -I DOCKER-USER -d 192.168.29.0/24 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
sudo netfilter-persistent save
```

* **Reason:** Docker evaluates `DOCKER-USER` before its internal container isolation chains, preserving LAN gateway forwarding for both internet and Tailscale subnets while containers run.