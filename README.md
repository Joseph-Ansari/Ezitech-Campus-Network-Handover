# Ezitech College Campus - Segmented, Redundant Network (Handover Package)

Public repo: https://github.com/Joseph-Ansari/Ezitech-Campus-Network-Handover (also in `link.txt`).

## Project status: all five planned tasks delivered
Each task in the plan has its deliverable in this repository. ACLs between VLANs, a second router and a management VLAN were not part of the five tasks and are listed under "Future improvements" below, so they are not claimed as built.
| # | Task | Deliverable |
|---|---|---|
| 1 | VLSM IP scheme and VLAN matrix | `docs/ip-vlan-plan.txt` |
| 2 | VLANs, access ports and 802.1Q trunks | `configs/*-running-config.txt` |
| 3 | EtherChannel between core switches | `outputs/show_etherchannel_summary.txt` |
| 4 | Inter-VLAN routing and DHCP relay | `configs/router.txt`, `outputs/` |
| 5 | Handover package | this repository |

## 1. Project overview
The college ran a flat LAN: student laptops reached exam and CCTV systems, and one switch or one link failure took floors down. This package documents a segmented and redundant replacement built in Cisco Packet Tracer: six VLANs, 802.1Q trunks, an EtherChannel between the core switches, and a router-on-a-stick with a DHCP relay.

## 2. Design
- **VLANs/VLSM:** six VLANs sized to need (table below).
- **Redundancy:** CORE1 and CORE2 are joined by a 2-link EtherChannel (Po1).
- **Inter-VLAN routing:** R1 Gi0/0 trunks to CORE1 Fa0/12 with a sub-interface per VLAN.
- **DHCP:** one central server (10.10.60.10) in VLAN 60, reached through `ip helper-address` on the client VLANs.

### IP / VLAN table
| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | ADMIN | 10.10.10.0/26 | 10.10.10.1 |
| 20 | STAFF | 10.10.20.0/25 | 10.10.20.1 |
| 30 | STUDENT | 10.10.30.0/24 | 10.10.30.1 |
| 40 | EXAM | 10.10.40.0/26 | 10.10.40.1 |
| 50 | CCTV | 10.10.50.0/26 | 10.10.50.1 |
| 60 | SERVERS | 10.10.60.0/28 | 10.10.60.1 |

### Topology diagram
![Topology](topology.PNG)

```
                 +-------+
                 |  R1   |  Gi0/0 (dot1q sub-interfaces .10-.60)
                 +---+---+
                     | trunk (CORE1 Fa0/12)
 DHCP-SRV --Fa0/11-- CORE1 ===== EtherChannel Po1 (Gi0/1+Gi0/2) ===== CORE2
 10.10.60.10         |  |                                              |  |
                ACCESS1 ACCESS2                                 ACCESS3 ACCESS4
                  PCs     PCs                                     PCs     PCs
```

## 3. Repository layout
- `configs/` - router and switch configs (`*-running-config.txt`, `router.txt`, `core1-changes.txt`, `dhcp-server-pools.txt`)
- `outputs/` - show-command and test outputs
- `docs/` - IP/VLAN plan, deployment steps, test checklist, command list
- `topology.pkt`, `topology.PNG` - Packet Tracer file and image
- `link.txt` - this repository's public URL

## 4. Deployment instructions
Full steps: `docs/deployment-steps.txt`. Short version:
1. Create the VLANs and trunks on all switches; set access ports per VLAN.
2. Build the EtherChannel between CORE1 and CORE2.
3. Cable R1 Gi0/0 to CORE1 Fa0/12; apply `configs/core1-changes.txt` and `configs/router.txt`.
4. Set up the DHCP server (10.10.60.10) with the pools in `configs/dhcp-server-pools.txt`.
5. Set clients to DHCP, run the test checklist, run `write memory` everywhere.

## 5. Test checklist
Full version with proof files: `docs/test-checklist.txt`.
1. VLANs exist and trunks are up (`show vlan brief`, `show interfaces trunk`).
2. EtherChannel Po1 is bundled (`show etherchannel summary`).
3. R1 sub-interfaces are up/up (`show ip interface brief`).
4. All six subnets are in `show ip route`, and Student pings Staff with 0% loss.
5. A client gets its address from DHCP server 10.10.60.10 through the relay.

### Routing table excerpt (R1)
```
C       10.10.10.0/26 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/25 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
C       10.10.40.0/26 is directly connected, GigabitEthernet0/0.40
C       10.10.50.0/26 is directly connected, GigabitEthernet0/0.50
C       10.10.60.0/28 is directly connected, GigabitEthernet0/0.60
```
Full output: `outputs/show_ip_route_r1.txt`.

## 6. Notes
The CORE1-CORE2 EtherChannel (Po1, Gi0/1 + Gi0/2) uses static mode (`channel-group 1 mode on`) on both cores, because LACP negotiation stayed suspended in Packet Tracer.

## 7. Future improvements (not built)
No ACLs between VLANs yet (students can still route to exam/CCTV), a single router (single point of failure), and no management VLAN.

## 8. Link
Public GitHub URL: see `link.txt`.
