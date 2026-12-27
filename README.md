# 3-routrt-rivp2-dhcp
Cisco Packet Tracer lab: 3 routers with RIPv2 dynamic routing and DHCP for automatic IP addressing.
# RIPv2 & DHCP Network Lab

A Cisco Packet Tracer project connecting multiple networks through three routers.

## Features
- 3 routers connecting separate LANs
- RIPv2 for dynamic routing
- DHCP for automatic IP address assignment

## How to Use
1. Open the `.pkt` file in Cisco Packet Tracer.
2. Wait for the links to come up and RIP to converge.
3. Set end devices to DHCP and check that they receive IP addresses.
4. Use `ping` to test connectivity between the networks.

## Verification Commands
- `show ip route`
- `show ip protocols`
- `show ip dhcp binding`
![Network Topology](topology.png)
