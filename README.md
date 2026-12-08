# Multi-Protocol Enterprise Network (Cisco Packet Tracer)

A 28-router enterprise network that runs **OSPF (two areas), EIGRP and RIP side by side** and joins them with **route redistribution**. It also uses a full **VLSM** addressing plan, **central DHCP**, **NAT** and **access control lists**.

Built as the term project for the Computer Networks Lab (CL-3001) at FAST-NUCES Islamabad, Fall 2025.

> **About this repository:** I built and demoed this project in Fall 2025 and kept it only on my laptop at the time. I uploaded it to GitHub in December 2026 so it can be part of my portfolio. The files are the original project files.

![Network topology](docs/topology.png)

## What's in the network

| Block | Routing protocol | Networks / servers |
|---|---|---|
| Row 1, Block 1 | **OSPF Area 1** | Networks A, B, C, D, E, Web Server |
| Row 1, Block 2 | **EIGRP AS 11** | Networks F, G, H, I, **DHCP Server 2** |
| Row 1, Block 3 | **RIP** | Network J, Data Server, Router 5 and Router 6 networks |
| Row 2, Block 1 | **RIP** | Networks M, N, TFTP Server, Router 9 network |
| Row 2, Block 3 | **OSPF Area 2** (via Area 0) | Network L, **DHCP Server 1**, Router 7 and Router 8 networks |

### Configured features
- **Routing:** OSPF Area 1, OSPF Area 2 (connected through Area 0), EIGRP AS 11 and two separate RIP domains.
- **Route redistribution** on four border routers:
  - Router 1: EIGRP ↔ OSPF Area 1
  - Router 2: EIGRP ↔ RIP
  - Router 3: OSPF Area 1 ↔ RIP
  - Router 4: OSPF Area 1 ↔ OSPF Area 2
- **DHCP:** two central servers.
  - DHCP 2 (EIGRP block) serves hosts in the EIGRP, OSPF Area 1 and first-row RIP blocks.
  - DHCP 1 (OSPF Area 2 block) serves hosts in OSPF Area 2 and the second-row RIP block.
  - Requests from other subnets reach the servers through DHCP relay (`ip helper-address`).
- **NAT** on Router 10 for Network G (private ↔ public address translation).
- **Access control lists:**
  - One PC in Network L cannot reach the Web Server.
  - One PC in Network E cannot reach the Data Server.
  - All of Network A is blocked from the TFTP Server.
  - All other traffic is permitted.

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
   show ip route                 ! routes learned from every protocol (O, D, R, O E2, D EX)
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
