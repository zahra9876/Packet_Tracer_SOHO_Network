# SOHO Network Project (Cisco Packet Tracer)

## 📌 Overview
This project simulates a **Small Office/Home Office (SOHO)** network using an **all-in-one wireless home router**. The router combines routing, switching, wireless access point, DHCP server, and firewall functionality in a single device — a typical setup for small networks.

## 🖧 Network Topology
The network consists of:
- **1x All-in-One Wireless Router** (Router, Switch, AP, DHCP Server, Firewall)
- **1x Switch** (extends wired connectivity)
- **3x PCs** (wired, connected via Fa0/0, Fa0/1 through the switch)
- **1x Laptop** (wireless)
- **1x Tablet/Smartphone** (wireless)

![Topology](topology.png)

## 🌐 IP Addressing Scheme

|      Device      |        IP Address        | Assignment |
|------------------|--------------------------|------------|
| Router (Gateway) |        192.168.1.1       |   Static   |
| DHCP Pool        |192.168.1.10–192.168.1.100|   Dynamic  |
| PCs              | Dynamic (DHCP)           | DHCP       |
| Laptop           | Dynamic (DHCP)           | DHCP       |
| Tablet           | 192.168.1.15 (example)   | DHCP       |

**Subnet Mask:** 255.255.255.0 (/24)

## ⚙️ Configuration Summary

### Router (GUI-based Home Router)
- Set Router IP to `192.168.1.1` / `255.255.255.0`
- Enabled DHCP Server, pool range `192.168.1.10 - 192.168.1.100`
- Configured Wireless SSID: `SOHO-Network`
- Security Mode: `WPA2-PSK` with a custom passphrase
- Password: `Soho12345`

### Switch
- Default configuration used (access ports for connected PCs)

### PCs
- Wired PCs configured with `PT-HOST-NM-1CFE` (Fast Ethernet NIC)
- IP Configuration set to **DHCP**

### Laptop
- Wireless NIC installed: `WPC300N`
- Connected to SSID with WPA2-PSK passphrase
- IP Configuration set to **DHCP**

### Tablet / Smartphone
- Built-in wireless interface
- Authentication: `WPA2-PSK`, Encryption: `AES`
- IP Configuration set to **DHCP**

## ✅ Testing & Verification
Connectivity was verified using `ping` between all devices:

```
C:\>ping 192.168.1.1

Reply from 192.168.1.1: bytes=32 time=1ms TTL=255
Reply from 192.168.1.1: bytes=32 time=0ms TTL=255
Reply from 192.168.1.1: bytes=32 time=1ms TTL=255
Reply from 192.168.1.1: bytes=32 time=0ms TTL=255

Ping statistics for 192.168.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

- ✅ PC → Router: Success
- ✅ PC → PC (wired): Success
- ✅ PC → Tablet (wired to wireless): Success
- ✅ Laptop → PCs: Success

## 🛠️ Troubleshooting Notes
A few real issues were encountered and resolved during setup:

1. **DHCP failing on wired PCs behind the switch** — caused by Spanning Tree Protocol (STP) delay. Fast-forwarding simulation time (or waiting ~30-60s) resolved it.
2. **PC not receiving an IP via wired connection** — the PC had a wireless NIC installed by default. Swapped it for a `PT-HOST-NM-1CFE` (wired Fast Ethernet module).
3. **Laptop wireless connection error** ("WMP300N or WPC300N required") — resolved by replacing the default wired NIC with a `WPC300N` wireless module.
4. **Router IP resetting after edit** — occurred because the **Save Settings** button wasn't clicked before navigating away.

## 📂 Files
- `SOHO-Network.pkt` — Packet Tracer project file
- `topology.png` — Network topology diagram

## 🎯 Skills Demonstrated
- SOHO/home router configuration (GUI-based)
- DHCP server setup
- Wireless security (WPA2-PSK/AES)
- Basic switch connectivity
- Network troubleshooting (NIC modules, STP delay, DHCP failures)
- End-to-end connectivity testing (ping)
