# VLSM Subnetting Calculations

## 1. Objective
This file shows how each subnet in the README was chosen. It matches the configs in `/configs`.

Address block: `10.10.0.0/16`. Each VLAN uses its own third octet (10, 20, 30...), so subnets never overlap.

## 2. Method

| Step | Rule | Formula |
|---|---|---|
| 1 | Add 20% growth | P = ceil(E x 1.20) |
| 2 | Add 1 gateway address | R = P + 1 |
| 3 | Keep usage at or below 80% | Target = R / 0.80 |
| 4 | Pick smallest subnet with enough usable hosts | Usable = 2^h - 2 |
| 5 | Prefix | 32 - h |

E = estimated endpoints, P = projected endpoints, R = addresses required.

## 3. Calculations

| VLAN | Name | E | P | R | Target (R/0.80) | Chosen | Usable | Utilization (R/Usable) |
|---:|---|---:|---:|---:|---:|---|---:|---:|
| 30 | STUDENT | 150 | 180 | 181 | 226.25 | /24 | 254 | 71.26% |
| 20 | STAFF | 60 | 72 | 73 | 91.25 | /25 | 126 | 57.94% |
| 10 | ADMIN | 25 | 30 | 31 | 38.75 | /26 | 62 | 50.00% |
| 40 | EXAM | 30 | 36 | 37 | 46.25 | /26 | 62 | 59.68% |
| 50 | CCTV | 35 | 42 | 43 | 53.75 | /26 | 62 | 69.35% |
| 60 | SERVERS | 8 | 10 | 11 | 13.75 | /28 | 14 | 78.57% |

## 4. Final Allocation

| VLAN | Name | Network | Mask | Gateway | Usable range | Broadcast |
|---:|---|---|---|---|---|---|
| 10 | ADMIN | 10.10.10.0/26 | 255.255.255.192 | 10.10.10.1 | 10.10.10.1 - 10.10.10.62 | 10.10.10.63 |
| 20 | STAFF | 10.10.20.0/25 | 255.255.255.128 | 10.10.20.1 | 10.10.20.1 - 10.10.20.126 | 10.10.20.127 |
| 30 | STUDENT | 10.10.30.0/24 | 255.255.255.0 | 10.10.30.1 | 10.10.30.1 - 10.10.30.254 | 10.10.30.255 |
| 40 | EXAM | 10.10.40.0/26 | 255.255.255.192 | 10.10.40.1 | 10.10.40.1 - 10.10.40.62 | 10.10.40.63 |
| 50 | CCTV | 10.10.50.0/26 | 255.255.255.192 | 10.10.50.1 | 10.10.50.1 - 10.10.50.62 | 10.10.50.63 |
| 60 | SERVERS | 10.10.60.0/28 | 255.255.255.240 | 10.10.60.1 | 10.10.60.1 - 10.10.60.14 | 10.10.60.15 |

DHCP server: `10.10.60.10` (inside VLAN 60 range).

## 5. Validation
- No subnets overlap.
- Every subnet has enough hosts for projected endpoints plus the gateway.
- VLAN IDs are unique: 10, 20, 30, 40, 50, 60.
- Values match `README.md`, `docs/ip-vlan-plan.txt`, `configs/router.txt` and `outputs/show_ip_route_r1.txt`.

## 6. Notes
- Endpoint counts (E) are estimates. Check them against the real device inventory before use.
- Not built: a second campus, WAN links, ACLs, a management VLAN (see README, Future improvements).
