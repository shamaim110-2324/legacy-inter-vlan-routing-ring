# Legacy Inter-VLAN Routing with a Redundant Switch Ring

**Shamaim Fatima** | BS Telecommunication Systems | Cisco CCNA trained

**Tool:** Cisco Packet Tracer

## Overview

I designed and configured a switched network with two VLANs and legacy (one router interface per VLAN) inter-VLAN routing. Five Cisco 2960 switches form a ring, so there is a redundant path between them, and a router connects the two VLANs. The aim was to show that devices in different VLANs can communicate through a router while staying separated at Layer 2.

## Network design

| Item | Details |
|---|---|
| Devices | 1 router, 5 switches (2960), 8 PCs |
| VLAN 10 | 192.168.1.0/24, gateway 192.168.1.1 (Router Gig0/0) |
| VLAN 20 | 192.168.2.0/24, gateway 192.168.2.1 (Router Gig0/1) |
| Topology | Switches connected in a ring |
| Router connection | Two cables to Switch0, each in an access port of its own VLAN |

## What I configured

- IP addresses on the router interfaces, and IPs, masks and gateways on all PCs
- VLAN 10 and VLAN 20 on every switch
- 802.1Q trunking on all switch-to-switch links
- Access ports for PCs and for the router-facing ports
- Spanning Tree Protocol (STP) to prevent loops in the ring, with one link blocked

## Results

- Devices in the same VLAN communicate across different switches (for example PC0 to PC2).
- Devices in different VLANs communicate through the router (for example PC2 to PC4).
- STP blocks one link in the ring and keeps the network loop-free.

## Screenshots

![Screenshot 1](Screenshot%20%2813%29.png)

![Screenshot 2](Screenshot%20%2814%29.png)

![Screenshot 3](Screenshot%20%2815%29.png)

![Screenshot 4](Screenshot%20%2816%29.png)

![Screenshot 5](Screenshot%20%2817%29.png)

![Screenshot 6](Screenshot%20%2818%29.png)

![Screenshot 7](Screenshot%20%2819%29.png)

![Screenshot 8](Screenshot%20%2820%29.png)

![Screenshot 9](Screenshot%20%2821%29.png)

![Screenshot 10](Screenshot%20%2822%29.png)

## Troubleshooting experience

- **Trunk and access mix-up:** the router ports were wrongly set as trunks, which broke all traffic. Setting them back to access ports fixed it.
- **Missing VLANs:** the blocked ring link sent traffic the long way round, so every switch on the path needed both VLANs.
- **Wrong port VLAN:** the PC ports on one switch were still in VLAN 1. I found this with `show vlan brief` and moved them to VLAN 10.

Commands used: `show vlan brief`, `show interfaces trunk`, `show spanning-tree`, `show ip interface brief`, `ping`.

## Skills demonstrated

VLANs, 802.1Q trunking, inter-VLAN routing, Spanning Tree Protocol, IP addressing, Cisco IOS CLI, network troubleshooting, documentation

## What I learned

Trunks are only needed where more than one VLAN shares a link. Router and PC ports are access ports. VLANs must exist on every switch along every possible path. A systematic, layer-by-layer approach finds faults faster than guessing.

## Files

- `legacy + stp concept.pkt`: the Packet Tracer lab file
