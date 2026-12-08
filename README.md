# Multi-Protocol Enterprise Network (Cisco Packet Tracer)

A 28-router enterprise network that runs **OSPF (two areas), EIGRP and RIP side by side** and joins them with **route redistribution**. It also uses a full **VLSM** addressing plan, **central DHCP**, **NAT** and **access control lists**.

Built as the term project for the Computer Networks Lab (CL-3001) at FAST-NUCES Islamabad, Fall 2025.

> **About this repository:** I built and demoed this project in Fall 2025 and kept it only on my laptop at the time. I uploaded it to GitHub in December 2026 so it can be part of my portfolio. The files are the original project files.

![Network topology](docs/topology.png)

## What's in the network

| Block | Routing protocol | Networks / servers |
|---|---|---|
| Row 1, Block 1 | **OSPF Area 1** | Networks A, B, C, D, E, Web Server |
| Row 1, Block 2 | **EIGRP AS 10** | Networks F, G, H, I, **DHCP Server 2** |
| Row 1, Block 3 | **RIP** | Network J, Data Server, Router 5 and Router 6 networks |
| Row 2, Block 1 | **RIP** | Networks M, N, TFTP Server, Router 9 network |
| Row 2, Block 3 | **OSPF Area 2** (via Area 0) | Network L, **DHCP Server 1**, Router 7 and Router 8 networks |

### Configured features
- **Routing:** OSPF process 10 (Area 1, backbone Area 0, Area 2), EIGRP AS 10 and two separate RIPv2 domains.
- **Two-way route redistribution** on three border routers, each with a seed metric:
  - Router 1: EIGRP ↔ OSPF Area 1 (`redistribute ospf 10 metric 10000 100 255 1 1500` and `redistribute eigrp 10 metric 100 metric-type 1 subnets`)
  - Router 2: EIGRP ↔ RIP, first row (`redistribute rip metric 10000 0 255 1 1500` and `redistribute eigrp 10 metric 5`)
  - Router 3: OSPF Area 1 ↔ RIP, second row (`redistribute rip metric 100 metric-type 1 subnets` and `redistribute ospf 10 metric 5`)
- **OSPF Area 1 ↔ Area 2:** joined through backbone **Area 0** by two area border routers (Router 4 and the Area 0 router), so routes pass between the areas as inter-area routes with no redistribution.
- **No loop paths:** the four routing domains (OSPF, EIGRP, RIP row 1, RIP row 2) connect in a tree. Each pair meets at only one router, so a redistributed route has no second way back into the domain it came from.
- **DHCP:** two central servers.
  - DHCP 2 (EIGRP block) serves hosts in the EIGRP, OSPF Area 1 and first-row RIP blocks.
  - DHCP 1 (OSPF Area 2 block) serves hosts in OSPF Area 2 and the second-row RIP block.
  - Requests from other subnets reach the servers through DHCP relay (`ip helper-address`).
- **NAT** on Router 10: static NAT maps a Network G host (199.216.4.19) to the public address 177.16.0.1. Fa0/1 (Network G) is `ip nat inside` and the other interfaces are `ip nat outside`.
- **Access control lists** (standard ACLs, applied inbound on the server router's WAN links):
  - One PC in Network L cannot reach the Web Server (`deny host 199.216.144.12`).
  - One PC in Network E cannot reach the Data Server (`deny host 199.219.0.11`).
  - All of Network A is blocked from the TFTP Server (`deny 199.218.0.0 0.0.255.255`).
  - Each ACL ends with `permit any`, so all other traffic is allowed.

## VLSM addressing plan

The base block is **199.216.0.0/13**. Each subnet was sized for its required host count, largest first. The full binary tree is in [`vlsm-tree.drawio`](vlsm-tree.drawio), and the hand calculation is in [`docs/vlsm-host-calculation.jpg`](docs/vlsm-host-calculation.jpg).

| Network | Required hosts | Block size | Prefix | Subnet |
|---|---:|---:|---|---|
| F | 65,639 | 131,072 | /15 | 199.220.0.0/15 |
| A | 52,952 | 65,536 | /16 | 199.218.0.0/16 |
| E | 60,240 | 65,536 | /16 | 199.219.0.0/16 |
| C | 9,493 | 16,384 | /18 | 199.216.64.0/18 |
| M | 4,994 | 8,192 | /19 | 199.216.32.0/19 |
| B | 2,272 | 4,096 | /20 | 199.216.16.0/20 |
| D | 2,314 | 4,096 | /20 | 199.216.128.0/20 |
| L | 2,502 | 4,096 | /20 | 199.216.144.0/20 |
| I | 1,132 | 2,048 | /21 | 199.216.8.0/21 |
| G | 583 | 1,024 | /22 | 199.216.4.0/22 |
| J | 977 | 1,024 | /22 | 199.216.160.0/22 |
| N | 686 | 1,024 | /22 | 199.216.164.0/22 |
| H | 377 | 512 | /23 | 199.216.2.0/23 |
| Web Server LAN | – | 131,072 | /15 | 199.222.0.0/15 |
| Data Server | – | 256 | /24 | 199.216.1.0/24 |
| TFTP Server | – | 128 | /25 | 199.216.0.128/25 |
| Router–router links (30) | 2 each | 4 | /30 | 199.216.0.0 – 199.216.0.119 |
| DHCP server links (2) | 2 each | 4 | /30 | 199.216.0.120/30, 199.216.0.124/30 |

Free subnets in the tree were assigned to the unlabelled networks on Routers 5 to 9, which have no fixed host requirement.

## Files

| File | Contents |
|---|---|
| `enterprise-network.pkt` | The complete Packet Tracer simulation |
| `vlsm-tree.drawio` | The VLSM subnetting tree (open it at [app.diagrams.net](https://app.diagrams.net)) |
| `docs/vlsm-host-calculation.jpg` | The hand calculation: host count → block size → prefix |
| `docs/topology.png` | The network layout |

## How to open and verify

1. Open `enterprise-network.pkt` in **Cisco Packet Tracer 8.2.2 or later**.
2. Useful commands on any router's CLI:
   ```
   show ip route                 ! routes from every protocol (O, O IA, O E1, D, D EX, R)
   show ip protocols             ! active protocols and redistribution settings
   show ip ospf neighbor         ! OSPF adjacencies
   show ip eigrp neighbors       ! EIGRP adjacencies
   show ip nat translations      ! on Router 10: NAT entries for Network G
   show access-lists             ! ACL hit counters
   ```
3. On a host, run `ipconfig /renew` to get an address from DHCP. Then `ping` hosts in other blocks to test reachability across the redistributed protocols. Pinging a blocked server from a filtered PC should fail.

## Skills used
Cisco IOS CLI · OSPF multi-area · EIGRP · RIPv2 · route redistribution · IPv4 subnetting and VLSM · DHCP relay · NAT · standard and extended ACLs · network troubleshooting

## Author
**Syed Muhammad Hassan**, BS Computer Science, FAST-NUCES Islamabad
[GitHub](https://github.com/syedhassan13) · [LinkedIn](https://linkedin.com/in/syed-muhammad-hassan-a73514281/)
