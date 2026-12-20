<div align="center">

# 🏢 Multi-Office Network — Cisco Packet Tracer

### Enterprise network design with dynamic routing (RIP v2), static IP planning and router CLI configuration

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet_Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![RIP v2](https://img.shields.io/badge/Routing-RIP_v2-125C40?style=for-the-badge)
![IPv4](https://img.shields.io/badge/IPv4-Subnetting-C9962C?style=for-the-badge)

![Multi-office network preview](assets/preview.gif)

▶️ **[Watch the preview video](assets/preview.mp4)**

</div>

---

## 📌 About the Project

This project simulates a complete **multi-office enterprise network** in Cisco Packet Tracer. Three offices, a Reception Area, a dedicated **Security Area** and a **Server Room** are interconnected through routers and switches, with PCs, IP phones, network printers and servers working across different subnets.

Devices use **static IP addressing**, and the routers share routes automatically using **RIP Version 2 (RIPv2)**, so every department can communicate with every other department without manual route entries.

## ✨ What Is Inside

- **6 network areas** — Reception, Office 1, Office 2, Office 3, Security Area and Server Room
- **4 routers** (Router3–Router6) configured through the Cisco IOS CLI
- **6 switches** connecting department devices
- **PCs, IP phones, printers and servers** distributed across the offices
- **Cisco ASA 5505 firewall** protecting the Security Area
- **RIP v2 dynamic routing** between all routers
- **Ping (ICMP) testing** verifying end-to-end connectivity

## 🗺️ Network Architecture

| Area | Network Address | Connected Router |
|---|---|---|
| Reception Area | 194.168.10.0/24 | Router5 |
| Office 1 | 193.168.10.0/24 | Router4 |
| Office 2 | 195.168.10.0/24 | Router5 |
| Office 3 | 196.168.10.0/24 | Router6 |
| Security Area | 197.168.10.0/24 | Router6 |
| Server Room | 192.168.10.0/24 | Router4 |

![Complete network topology](assets/screenshots/01-network-topology.png)

*Complete multi-office topology: offices, Security Area, Server Room and the router backbone.*

## 🌐 IP Addressing Plan

Static IPs with subnet mask **255.255.255.0** throughout:

| Department | Device | IP Address | Default Gateway |
|---|---|---|---|
| Office 1 | PC | 192.168.10.10 | 192.168.10.1 |
| Office 2 | PC | 195.168.10.11 | 195.168.10.1 |
| Office 3 | PC | 196.168.10.12 | 196.168.10.1 |
| Server Room | Server | 193.168.10.100 | 193.168.10.1 |
| Security Area | PC | 197.168.10.13 | 197.168.10.1 |
| Reception | Printer | 194.168.10.50 | 194.168.10.1 |

## 🔄 Dynamic Routing — RIP Version 2

Each router runs RIP v2 with `no auto-summary`, advertising its connected networks so routes are learned automatically:

| Router | Advertised Networks |
|---|---|
| Router3 | 14.12.10.0 |
| Router4 | 192.168.10.0, 193.168.10.0, 11.12.11.0 |
| Router5 | 194.168.10.0, 195.168.10.0, 11.12.11.0, 13.12.10.0 |
| Router6 | 196.168.10.0, 197.168.10.0, 13.12.10.0, 14.12.10.0 |

![Router RIP configurations](assets/screenshots/02-router-configurations.png)

*RIP v2 CLI configuration of Router3, Router4 and Router5.*

![Router6 RIP configuration](assets/screenshots/03-router6-rip-config.png)

*Router6 connects Office 3 and the Security Area, linked to Router5 and Router3.*

## 🧪 Testing and Results

Connectivity was verified with ICMP ping tests between PCs, printers and servers across different subnets. All tests returned **Successful**, confirming that dynamic routing works end to end and IP phones function where configured.

![Ping testing results](assets/screenshots/04-ping-testing-results.png)

*Successful ICMP results between devices in different offices.*

## 🛠️ Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network design and simulation |
| Cisco IOS CLI | Router configuration |
| IPv4 + Subnetting | Addressing and network segmentation |
| RIP Version 2 | Dynamic routing |
| Cisco ASA 5505 | Firewall for the Security Area |
| Ping (ICMP) | Connectivity testing |

## 📁 Files Included

| File | Description |
|---|---|
| `MUDASSIRPROJECT .pkt` | Complete Packet Tracer topology — open this first |
| `CN PROJECT.pptx` | Project presentation with design, configuration and testing |
| `router 4.txt` | Router4 RIP configuration commands |
| `router 5.txt` | Router5 RIP configuration commands |
| `router 6.txt` | Router6 RIP configuration commands |
| `assets/` | Preview GIF/video and screenshots used in this README |

## 🚀 How to Open and Run

1. Install **Cisco Packet Tracer**.
2. Clone or download this repository.
3. Open `MUDASSIRPROJECT .pkt` in Packet Tracer.
4. Click any router and open the **CLI** tab to review its configuration.
5. Select a PC, open **Command Prompt**, and `ping` a device in another office to test connectivity.
6. Use **Simulation mode** to watch packets travel between departments.

## 📚 What I Learned

Enterprise network design, IPv4 subnetting, Cisco IOS CLI, dynamic routing with RIP v2, firewall placement, and systematic connectivity testing and troubleshooting.

## 🔮 Future Improvements

VLANs for departmental segmentation, ACLs for traffic filtering, DHCP for automatic IP allocation, and stronger firewall policies.

---

<div align="center">

**Author:** Mudassir Ghazi · [@marwat-12](https://github.com/marwat-12)

⭐ *If you find this project useful, consider giving it a star!*

</div>
