# IP Addressing and Network Plan

## 1. Headquarters VLANs

| VLAN | Name | Network | CORE-1 SVI | CORE-2 SVI | HSRP Virtual IP |
|---|---|---|---|---|---|
| 10 | HR | 10.10.10.0/24 | 10.10.10.2 | 10.10.10.3 | 10.10.10.1 |
| 20 | IT | 10.10.20.0/24 | 10.10.20.2 | 10.10.20.3 | 10.10.20.1 |
| 30 | FINANCE | 10.10.30.0/24 | 10.10.30.2 | 10.10.30.3 | 10.10.30.1 |
| 40 | GUEST | 10.10.40.0/24 | 10.10.40.2 | 10.10.40.3 | 10.10.40.1 |
| 50 | SERVERS | 10.10.50.0/24 | 10.10.50.2 | 10.10.50.3 | 10.10.50.1 |
| 99 | MANAGEMENT | 10.10.99.0/24 | 10.10.99.2 | 10.10.99.3 | 10.10.99.1 |

VLAN 77 is reserved as the native VLAN and does not have a user subnet.

## 2. Branch Networks

| Location | VLAN | Network | Router Gateway |
|---|---|---|---|
| Delhi | 110 | 10.10.110.0/24 | 10.10.110.1 |
| Bangalore | 120 | 10.10.120.0/24 | 10.10.120.1 |

## 3. Server Addressing

| Device | IP Address | Default Gateway | Purpose |
|---|---|---|---|
| SRV-DHCP | 10.10.50.10 | 10.10.50.1 | DHCP services |
| SRV-DNS | 10.10.50.20 | 10.10.50.1 | DNS services |

DNS record:

`www.securenet.local → 10.10.50.20`

## 4. Routed Point-to-Point Links

| Connection | Device Interface | IP Address | Subnet |
|---|---|---|---|
| HQ Router – CORE-1 | R-HQ Gi0/0 | 10.10.254.1 | /30 |
| HQ Router – CORE-1 | CORE-1 Fa0/3 | 10.10.254.2 | /30 |
| HQ – Delhi | R-HQ Gi0/1 | 10.10.254.5 | /30 |
| HQ – Delhi | R-BR1 Gi0/1 | 10.10.254.6 | /30 |
| HQ – Bangalore | R-HQ Gi0/2 | 10.10.254.9 | /30 |
| HQ – Bangalore | R-BR2 Gi0/1 | 10.10.254.10 | /30 |
| CORE-1 – CORE-2 | CORE-1 Fa0/23 | 10.10.254.13 | /30 |
| CORE-1 – CORE-2 | CORE-2 Fa0/23 | 10.10.254.14 | /30 |

## 5. Routing and Gateway Redundancy

- OSPF Process ID: 10
- OSPF Area: 0
- HSRP Virtual IP: `.1` for each HQ user and server VLAN
- CORE-1 HSRP Priority: 110
- CORE-2 HSRP Priority: 100

CORE-1 is configured as the preferred active HSRP device, with CORE-2 providing standby gateway functionality.

## 6. DHCP Address Allocation

The DHCP server provides addresses to the following networks:

- HR – 10.10.10.0/24
- IT – 10.10.20.0/24
- FINANCE – 10.10.30.0/24
- GUEST – 10.10.40.0/24
- DELHI – 10.10.110.0/24
- BANGALORE – 10.10.120.0/24

The configured DHCP pools use `.100` as the starting host address.

## 7. Addressing Notes

- All listed user and server VLAN networks use a /24 subnet mask.
- Point-to-point routed links use /30 subnets.
- The HSRP virtual IP serves as the default gateway for HQ VLANs.
- Branch routers provide the default gateways for their respective branch networks.
- Actual DHCP client addresses may vary depending on lease allocation.
