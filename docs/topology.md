# Topology (as built and tested)

This is the network that the configs in `/configs` and the outputs in `/outputs` describe. Image: `../topology.PNG`, file: `../topology.pkt`.

## Devices
| Device | Model | Role |
|---|---|---|
| CORE1 | 3560 | Core switch, STP root for VLANs 10-60, connects R1 and the DHCP server |
| CORE2 | 3560 | Core switch, backup root (priority 28672) |
| ACCESS1, ACCESS2 | 2960 | Access switches, uplinks to CORE1 |
| ACCESS3, ACCESS4 | 2960 | Access switches, uplinks to CORE2 |
| R1 | 2911 | Router-on-a-stick, inter-VLAN routing and DHCP relay |
| Server0 | Server-PT | DHCP server 10.10.60.10 (VLAN 60) |

## Links
- CORE1 Gi0/1 + Gi0/2 <-> CORE2 Gi0/1 + Gi0/2: EtherChannel Po1 (static, `mode on`), 802.1Q trunk, VLANs 10-60
- R1 Gi0/0 <-> CORE1 Fa0/12: 802.1Q trunk (sub-interfaces Gi0/0.10 to Gi0/0.60)
- Server0 Fa0 <-> CORE1 Fa0/11: access port, VLAN 60
- Access switches: trunks (VLANs 10-60) to the core switches; PC ports are access ports in their VLAN

## VLANs and subnets (the only addressing plan in this repo)
| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | ADMIN | 10.10.10.0/26 | 10.10.10.1 |
| 20 | STAFF | 10.10.20.0/25 | 10.10.20.1 |
| 30 | STUDENT | 10.10.30.0/24 | 10.10.30.1 |
| 40 | EXAM | 10.10.40.0/26 | 10.10.40.1 |
| 50 | CCTV | 10.10.50.0/26 | 10.10.50.1 |
| 60 | SERVERS | 10.10.60.0/28 | 10.10.60.1 |

## Verified by
`outputs/show_ip_route_r1.txt`, `outputs/ping_cross_vlan.txt`, `outputs/dhcp_lease.txt`, `outputs/show_etherchannel_summary.txt`.
