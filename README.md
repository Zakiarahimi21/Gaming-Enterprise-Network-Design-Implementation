# Gaming Enterprise Network Design & Implementation

A scalable enterprise network designed and implemented in **Cisco Packet Tracer** for a gaming company supporting **3,000+ concurrent users**. The project follows the industry-standard **Three-Tier Hierarchical Network Architecture** and demonstrates enterprise networking concepts including VLAN segmentation, inter-VLAN routing, DHCP relay, DNS, NAT, redundancy, and firewall security.

---

## Overview

This project was developed as part of the **Computer Communication Networks (CSCI 3000)** course at the **Asian University for Women**.

The objective was to design a secure, scalable, and fault-tolerant enterprise network capable of supporting a large gaming organization while following modern networking best practices.

---

## Key Features

### Enterprise Network Architecture
- Three-tier hierarchical network design
  - Core Layer
  - Distribution Layer
  - Access Layer
- Supports over **3,000 simultaneous users**
- Modular and scalable infrastructure

### VLAN Segmentation
- VLAN 10 – Gaming
- VLAN 20 – Staff
- VLAN 30 – Guest
- VLAN 99 – Management

Provides:
- Traffic isolation
- Improved security
- Reduced broadcast traffic
- Easier network management

### Layer 3 Routing
- Inter-VLAN routing using Cisco multilayer switches
- Static routing between network segments
- Default route configuration

### Network Services
- DHCP server with DHCP Relay (`ip helper-address`)
- DNS server for internal name resolution
- Network Address Translation (NAT/PAT)
- Centralized IP management

### Security
- Cisco ASA 5505 Firewall
- VLAN isolation
- Access control
- Secure network boundaries

### High Availability
- Dual Core Switches
- Dual Edge Routers
- Dual ISP Connections
- Redundant Distribution Links

Designed to eliminate single points of failure.

---

## Network Topology

The enterprise network follows Cisco's hierarchical design model.

```
                Internet
              ISP 1     ISP 2
                 \      /
                ASA Firewall
                  /      \
         Main Router   Backup Router
              \          /
         Core Switch 1 -- Core Switch 2
             /   |   \
      Distribution Layer
             |
        Access Layer
             |
      Gaming | Staff | Guest
```

---

## Technologies & Devices

| Component | Model |
|----------|--------|
| Cisco Packet Tracer | Simulation Platform |
| Cisco 3560 | Multilayer Core Switch |
| Cisco 2960 | Distribution & Access Switch |
| Cisco 2811 | Edge Router |
| Cisco ASA 5505 | Firewall |
| DHCP Server | IP Address Management |
| DNS Server | Name Resolution |

---

## IP Addressing

| VLAN | Department | Network | CIDR |
|------|------------|---------|------|
| VLAN 10 | Gaming | 10.10.0.0 | /22 |
| VLAN 20 | Staff | 10.20.0.0 | /22 |
| VLAN 30 | Guest | 10.30.0.0 | /22 |
| VLAN 99 | Management | 10.99.0.0 | /24 |

Private addressing uses the **10.0.0.0/8** address space with efficient subnetting.

---

## Network Services

### DHCP
- Automatic IP allocation
- Four DHCP pools
- DHCP relay using `ip helper-address`

### DNS
- Internal domain name resolution
- Static DNS server

### NAT
- PAT (Port Address Translation)
- Internet connectivity for internal users
- Single public IP shared across the enterprise

---

## Redundancy

The network includes multiple redundancy mechanisms:

- Dual ISP connections
- Backup edge router
- Dual core switches
- Redundant trunk links
- Distribution switch redundancy

These features ensure continuous network availability even during hardware failures.

---

## Testing & Validation

The network was verified through Cisco Packet Tracer simulations.

### Successfully Tested

- DHCP address assignment
- VLAN connectivity
- Inter-VLAN routing
- DNS resolution
- Server accessibility
- Static routing
- Redundancy mechanisms

### Network Status

| Feature | Status |
|----------|--------|
| DHCP | Completed |
| VLAN Configuration | Completed |
| Inter-VLAN Routing | Completed |
| Static Routing | Completed |
| DNS | Completed |
| NAT | Completed |
| Redundancy | Completed |
| Firewall Configuration | Completed |

---

## Project Structure

```
Gaming-Enterprise-Network/
│
├── CCN Project Report.pdf
├── CCN Presentation.pptx
├── Network Topology.pkt
├── README.md
└── screenshots/
```

---

## Learning Outcomes

This project demonstrates practical experience with:

- Enterprise Network Design
- Cisco Packet Tracer
- VLAN Configuration
- Inter-VLAN Routing
- Static Routing
- DHCP & DHCP Relay
- DNS Configuration
- NAT & PAT
- Cisco ASA Firewall
- Enterprise IP Subnetting
- Network Redundancy
- Troubleshooting
- Network Testing and Verification

---

## Future Improvements

- OSPF or EIGRP dynamic routing
- HSRP/VRRP gateway redundancy
- ACL-based security policies
- VPN connectivity
- Network monitoring (SNMP)
- Syslog server integration
- IPv6 implementation
- QoS for gaming traffic

---

## Authors
**Zakia Rahimi**
---
## License

This project was developed for educational purposes as part of the Computer Communication Networks course.
