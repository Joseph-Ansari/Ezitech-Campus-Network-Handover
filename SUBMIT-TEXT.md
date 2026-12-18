# Text for the portal

## What you did
I built router-on-a-stick: R1 connects to a CORE1 trunk port and has dot1q sub-interfaces for VLANs 10-60, with ip helper-address pointing to a DHCP server in the SERVERS VLAN. Hosts in different VLANs can now ping each other and get DHCP leases through the relay. The hardest part was finding free ports on CORE1 (I used Fa0/12 for the router), and I left out ACLs and router redundancy.

## Supervisor question: where is configs/router.txt and why built that way?
It is in the repo at configs/router.txt. I used one physical link with a sub-interface per VLAN (encapsulation dot1q plus a gateway IP) so one router port routes between all VLANs without needing six cables. The helper-address on each client VLAN relays DHCP broadcasts to the single central server, so I did not need a DHCP server in every VLAN.
