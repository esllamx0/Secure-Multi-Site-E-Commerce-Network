# Secure Multi-Site E-Commerce Network

A secure and redundant multi-site enterprise network designed and implemented using Cisco Packet Tracer.

## Project Overview

This project demonstrates the design and implementation of a secure e-commerce network connecting a Headquarters (HQ), a remote Branch, and a public-facing DMZ.

The network provides secure communication between different departments while enforcing access control policies to protect sensitive resources.

## Network Architecture

The network consists of four main zones:

- **Headquarters (HQ):** Core network with redundant Layer 3 switches.
- **Branch:** Remote office connected through a WAN serial link.
- **DMZ:** Hosts the public-facing web server.
- **Internet:** Simulated ISP network for external connectivity.

## Technologies Implemented

- VLANs and Inter-VLAN Routing
- HSRP for Gateway Redundancy
- EtherChannel
- Rapid PVST+
- OSPF (Area 0)
- OSPFv3 and IPv6
- NAT and PAT
- DHCP and DHCP Relay
- DNS
- Extended ACLs
- Wireless Guest Access (WPA2-PSK)
- Port Security
- DHCP Snooping

## IP Addressing

| Network | Address Range |
|---|---|
| HQ | 10.10.0.0/16 |
| Branch | 10.20.0.0/16 |
| DMZ | 172.16.100.0/28 |
| Simulated Internet | 203.0.113.0/24 |

## Security Implementation

The network uses extended ACLs to enforce traffic restrictions:

- Guest users can access the Internet but cannot access internal networks.
- Employees can access application servers but are restricted from the database.
- External users can access only the public web server through HTTP/HTTPS.
- Management VLAN provides administrative access.
- Database and internal resources are protected through network segmentation and access control.

## Redundancy and Routing

- HSRP provides redundant default gateways.
- OSPF dynamically exchanges routes between HQ and Branch.
- EtherChannel provides bundled connectivity between core switches.
- Rapid PVST+ prevents Layer 2 switching loops.

## Testing and Verification

The network was tested using Cisco Packet Tracer.

Verification included:

- VLAN and trunk verification.
- HSRP active/standby verification.
- OSPF neighbor and routing table verification.
- DHCP address assignment.
- NAT/PAT connectivity.
- Web server access from the simulated Internet.
- ACL allowed and denied traffic tests.
- IPv6 connectivity.

## Network Implementation & Verification Screenshots

### 1. Network Topology

![Network Topology](Screenshots/Topology.png)

### 2. HSRP Gateway Redundancy

![HSRP Core 1](Screenshots/HSRP-Core1.png)

![HSRP Core 2](Screenshots/HSRP-Core2.png)

### 3. OSPF Routing

![OSPF Verification](Screenshots/OSPF-Verification.png)

### 4. EtherChannel

![EtherChannel](Screenshots/EtherChannel.png)

### 5. VLAN Verification

![VLAN Verification](Screenshots/VLAN-Verification.png)

### 6. DHCP Verification

![DHCP Verification](Screenshots/DHCP-Verification.png)

### 7. ACL Configuration

![ACL Configuration](Screenshots/ACL-Configuration.png)

### 8. Wireless Guest Access

![Wireless Guest Access](Screenshots/Wireless-Guest-Access.png)

### 9. SSH Management

![SSH Management](Screenshots/SSH-Management.png)

## Project Files

- `secure-ecommerce-v1.pkt` – Cisco Packet Tracer topology.
- `SECURE E-COMMERCE NETWORK.pdf` – Detailed project documentation.
- `Screenshots/` – Network topology and verification evidence.
- `Configurations/` – Device configuration files.

## Tools

- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

## Author

**Eslam **

Network Engineering | CCNA 200-301 Topics
amiraaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
