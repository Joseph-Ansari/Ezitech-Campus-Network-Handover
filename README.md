# Task 4 - Network Segmentation and Redundant Switching (Router-on-a-Stick + DHCP Relay)

Cisco Packet Tracer campus network: 2 core switches (3560) joined by an EtherChannel, 4 access switches (2960), PCs, one router (R1) and one DHCP server.

## 1. Topology
R1 Gi0/0 --- CORE1 Fa0/12 (802.1Q trunk). DHCP-SRV --- CORE1 Fa0/11 (access, VLAN 60). CORE1 and CORE2 are joined by EtherChannel Po1 (Fa0/2, Fa0/3). File: `topology.pkt`.

## 2. VLAN and IP plan
| VLAN | Name | Subnet | Gateway (R1 sub-interface) |
|---|---|---|---|
| 10 | ADMIN | 10.10.10.0/26 | 10.10.10.1 (Gi0/0.10) |
| 20 | STAFF | 10.10.20.0/25 | 10.10.20.1 (Gi0/0.20) |
| 30 | STUDENT | 10.10.30.0/24 | 10.10.30.1 (Gi0/0.30) |
| 40 | EXAM | 10.10.40.0/26 | 10.10.40.1 (Gi0/0.40) |
| 50 | CCTV | 10.10.50.0/26 | 10.10.50.1 (Gi0/0.50) |
| 60 | SERVERS | 10.10.60.0/28 | 10.10.60.1 (Gi0/0.60) |

## 3. What was built
- CORE1 Fa0/12 is a dot1q trunk (VLANs 10-60) to R1 Gi0/0. See `configs/core1-changes.txt`.
- R1 has one sub-interface per VLAN with `encapsulation dot1q <id>` and the gateway IP. See `configs/router.txt`.
- `ip helper-address 10.10.60.10` is on the sub-interfaces of VLANs 10-50, so DHCP broadcasts are relayed to the server in VLAN 60.
- The DHCP server has one pool per VLAN. See `configs/dhcp-server-pools.txt`.
- The router uses Fa0/12 because CORE1 Gig0/1 was already in use. The link runs at 100 Mbps, which is fine for a lab.

## 4. Tests
- Cross-VLAN ping, Student to Staff: `outputs/ping_cross_vlan.txt`
- DHCP lease via relay: `outputs/dhcp_lease.txt`

## 5. Left out
No ACLs between VLANs, no VLAN 99 management, and no second router (single point of failure).

## 6. Routing table (R1, `show ip route`)
```
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 12 subnets, 5 masks
C       10.10.10.0/26 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/25 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
C       10.10.40.0/26 is directly connected, GigabitEthernet0/0.40
L       10.10.40.1/32 is directly connected, GigabitEthernet0/0.40
C       10.10.50.0/26 is directly connected, GigabitEthernet0/0.50
L       10.10.50.1/32 is directly connected, GigabitEthernet0/0.50
C       10.10.60.0/28 is directly connected, GigabitEthernet0/0.60
L       10.10.60.1/32 is directly connected, GigabitEthernet0/0.60
```
All six VLAN subnets are present.
