# Multi-Site Enterprise Network Lab

A multi-site enterprise network designed and implemented using Cisco Packet Tracer as a practical CCNA networking project.

## Project Overview

This project simulates an enterprise network with a headquarters and two branch offices located in Delhi and Bangalore.

The main objective was to build a network that supports communication between different departments, centralized network services, dynamic routing and gateway redundancy.

The network was configured and tested using Cisco IOS commands in Packet Tracer.

## Network Architecture

The topology includes:

- 3 Cisco 2911 routers
- 2 Cisco 3560 multilayer switches
- 4 Cisco 2960 access switches
- 6 end-user PCs
- 1 DHCP server
- 1 DNS server
- 1 headquarters network
- 2 branch networks

## Technologies Used

| Technology | Implementation |
|---|---|
| VLANs | Department-wise network segmentation |
| Inter-VLAN Routing | Layer 3 multilayer switches |
| OSPF | Dynamic routing, Process 10 |
| HSRP | Default gateway redundancy |
| Rapid PVST+ | Spanning tree |
| Ethernet Trunking | VLAN traffic between switches |
| DHCP | Centralized IP address allocation |
| DHCP Relay | `ip helper-address` |
| DNS | Internal hostname resolution |
| SSH | Secure device management |
| Port Security | Sticky MAC address learning |

## VLAN and Network Segmentation

| VLAN | Department | Network |
|---|---|---|
| 10 | HR | 10.10.10.0/24 |
| 20 | IT | 10.10.20.0/24 |
| 30 | Finance | 10.10.30.0/24 |
| 40 | Guest | 10.10.40.0/24 |
| 50 | Servers | 10.10.50.0/24 |
| 77 | Native | No user subnet |
| 99 | Management | 10.10.99.0/24 |
| 110 | Delhi Branch | 10.10.110.0/24 |
| 120 | Bangalore Branch | 10.10.120.0/24 |

## Network Services

**DHCP:** A centralized DHCP server at 10.10.50.10 provides dynamic IP addresses to the HQ departments and both branch networks.

**DNS:** An internal DNS server at 10.10.50.20 resolves the hostname `www.securenet.local`.

**Routing:** OSPF enables communication between the headquarters, multilayer switches and branch routers.

**Redundancy:** HSRP provides virtual default gateways for the headquarters VLANs.

## Network Security

The following basic security configurations were implemented:

- SSH-based remote management
- Local user authentication
- Password encryption
- VLAN segmentation
- Port security with sticky MAC learning
- Restrict mode for port-security violations

DHCP Snooping and Dynamic ARP Inspection were explored during implementation but are currently disabled. They are listed as future improvements rather than active security features.

## Verification and Testing

The network was tested for:

- DHCP address allocation
- Inter-VLAN connectivity
- Communication with DHCP and DNS servers
- Connectivity between headquarters and branch offices
- OSPF neighbor relationships
- HSRP active and standby states
- Port-security operation
- End-to-end connectivity using ICMP ping

The tested network destinations responded successfully during final connectivity verification.

## Tools

- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4 addressing and subnetting

## Future Improvements

- Implement DHCP Snooping with correctly configured trusted interfaces.
- Enable and validate Dynamic ARP Inspection.
- Implement ACLs for inter-VLAN traffic control.
- Add network monitoring and logging.

## Project Files

The Packet Tracer simulation file and configuration verification screenshots are available in this repository.

---

**Project:** Multi-Site Enterprise Network Lab  
**Focus:** Routing, Switching, Network Segmentation and Infrastructure Security
