# TP1: Network Simulation: DHCP, EIGRP, VLANs & ACL
## Project Overview
This lab simulates a small enterprise-style network using Cisco Packet Tracer.  
It demonstrates practical concepts in networking including **dynamic routing, VLANs, centralized DHCP, and basic security with ACLs and security Port**.  

The goal of this project is to show how multiple networks can communicate, how IP addresses can be assigned dynamically, and how traffic can be controlled securely across VLANs.
## Network Topology
![Diagrame](diagrame.png)

The network consists of:
- **Three routers**:
- One **central router acting as a DHCP server**  
- Two **routers acting as DHCP relay agents** to forward requests from remote VLANs  
- **three switches** connecting multiple PCs  
- **Multiple PCs in different LANs/VLANs**  
- **Serial links between routers** to simulate WAN connections
## IP Addressing Summary
- **LAN Networks:** 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.0.0/24, 192.168.3.0/24
- **WAN Links:** Point-to-point serial connections between routers  
- **Default Gateway:** Each VLAN has its own subinterface IP on the router
## Project Files
- `README.md` :Project documentation
- `diagram.png` : Network diagram  
- `configs` : Running configurations  
- `Testing` : Screenshots
- `TP1.pkt`: Packet Tracer topology  
### VLANs & Subnets
- Each VLAN represents a separate network.    
- PCs in different VLANs require **routing** to communicate, handled by the routers using **EIGRP**.  
## Technologies & Concepts Used
### Routing "EIGRP"
- **EIGRP (Enhanced Interior Gateway Routing Protocol)** is used for dynamic routing between all routers.  
- It ensures that devices in different VLANs and subnets can communicate.  
- `no auto-summary` is enabled to prevent automatic summarization of subnets.
### DHCP & DHCP Relay
- The central router acts as a **DHCP server**, assigning IP addresses to PCs in multiple networks.  
- DHCP Relay  is configured on the routers connecting remote VLANs to forward DHCP requests to the central server.
### Access Control Lists (ACL)
- An **extended ACL** is used to control traffic between host pc and vlan 50 without blocking essential services such as DHCP.
### Port Security
- Was configured on switch access interfaces connected to end devices (VLAN 50).
Each port allows only one MAC address, protecting the network from unauthorized devices.   
- Violation policy is set to `restrict` and MAC addresses are learned automatically. 
## Testing
- PCs automatically receive IP addresses from the router DHCP server.
![Testing](Testing/DHCP-test.png)
![Testing](Testing/Ping-test.png)
- Inter-VLAN routing works correctly.
- ACL rules are tested with ping to confirm traffic filtering.
- Port Security verified: only the intended device can access VLAN 50 port.

## Learning Outcomes
By completing this lab, I demonstrated the ability to:

- Design a multi-router network with multiple VLANs  
- Configure **EIGRP** for dynamic routing across different subnets  
- Implement centralized **DHCP** with **relay agents**  
- Apply **extended ACLs** to restrict specific traffic while allowing essential services  
- Understand and visualize **VLAN segmentation**
- Secure Ports 
## Author
**Chaymae Hateb**  