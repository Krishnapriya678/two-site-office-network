# two-site-office-network
Two-site office network implementation using Cisco routers, VLANs and Router-on-a-Stick inter-VLAN routing in Packet Tracer.

# Two-Site office network intervlan routing Using Routers

## Project Overview

This project demonstrates a two-site network implementation using Cisco 2911 routers and Cisco 2960 Layer 2 switches in Cisco Packet Tracer.

Router-on-a-Stick is implemented to enable communication between different VLANs within each site. Both sites are interconnected through a WAN connection.

## Network Topology

The network consists of two independent sites:

- Site 1: Router1 and Site1 switch
- Site 2: Router2 and Site2 Switch

Each site contains two VLANs:

- VLAN 10 - Staff
- VLAN 20 - Guest

## Network Architecture

| Component | Details |
|---|---|
| Routers | 2 Cisco 2911 |
| Switches | 2 Cisco 2960 |
| End Devices | 8 PCs |
| Routing Method | Router-on-a-Stick |
| VLAN Trunking | IEEE 802.1Q |
| WAN Network | 10.0.12.0/30 |
| Inter-site Routing | dynamic Routing - OSPF|

## IP Addressing Scheme

### Site 1

| VLAN | Network | Gateway |
|---|---|---|
| VLAN 10 - Staff | 10.1.10.0/24 | 10.1.10.1 |
| VLAN 20 - Guest | 10.1.20.0/24 | 10.1.20.1 |

### Site 2

| VLAN | Network | Gateway |
|---|---|---|
| VLAN 10 - Staff | 10.2.10.0/24 | 10.2.10.1 |
| VLAN 20 - Guest | 10.2.20.0/24 | 10.2.20.1 |

### WAN Connection

| Router | IP Address |
|---|---|
| Router1 | 10.0.12.1/30 |
| Router2 | 10.0.12.2/30 |

## Technologies and Concepts

- Cisco Packet Tracer
- VLAN Configuration
- Inter-VLAN Routing
- Router-on-a-Stick
- IEEE 802.1Q Encapsulation
- Router Subinterfaces
- Trunk Configuration
- WAN Connectivity
- Dynamic Routing
- IP Addressing and Subnetting

## Implementation Steps

1. Created VLAN 10 and VLAN 20 on both switches.
2. Assigned switch access ports to their respective VLANs.
3. Configured trunk connections between routers and switches.
4. Created router subinterfaces for each VLAN.
5. Configured 802.1Q encapsulation.
6. Assigned IP addresses to router subinterfaces.
7. Established WAN connectivity between both routers.
8. Configured dynamic routes using OSPF for remote network communication.

## Verification

The following tests are included in the project:

- VLAN connectivity within Site 1.
- VLAN connectivity within Site 2.
- Inter-site communication.
- Communication between different VLANs across sites.
- Router interface and routing table verification.

Refer to the Testing-and-Verification.txt file for the test details and actual results.

## Repository Structure

- Configurations/ - Router and switch configurations.
- Documentation/ - IP addressing and testing documentation.
- Screenshots/ - Network topology and verification screenshots.
- Two-Site-Office-Network.pkt - Packet Tracer project file.

## How to Use

1. Download the Packet Tracer (.pkt) file.
2. Open it using Cisco Packet Tracer.
3. Inspect router and switch configurations.
4. Check VLAN assignments and routing tables.
5. Perform ping tests to verify connectivity.

## Learning Outcomes

- Understanding VLAN segmentation.
- Implementing Router-on-a-Stick inter-VLAN routing.
- Configuring router subinterfaces.
- Understanding 802.1Q trunking.
- Establishing communication between different sites.
- Configuring dynamic routes between remote networks by using OSPF.

## Tools Used

Cisco Packet Tracer

## Author

Krishnapriya C P

