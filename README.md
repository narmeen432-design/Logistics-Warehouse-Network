# Logistics & Warehouse Network Design and Implementation

A Computer Networks Lab Final Project designed and implemented using Cisco Packet Tracer.

## Project Overview
This project simulates a secure and organized network infrastructure for a logistics and warehouse organization.

## Technologies Used
- Cisco Packet Tracer v6
- Cisco Routers and Switches
- VLANs and Inter-VLAN Routing
- DHCP and DNS
- NAT Overload
- Access Control Lists (ACLs)
- SSH Remote Management
- HTTP Web Server

## VLAN Design

| VLAN ID | Department | Network |
|---|---|---|
| 10 | Admin | 192.168.10.0/24 |
| 20 | Warehouse | 192.168.20.0/24 |
| 30 | Dispatch | 192.168.30.0/24 |
| 40 | IT | 192.168.40.0/24 |
| 50 | Servers | 192.168.50.0/24 |
| 60 | Staff Wi-Fi | 192.168.60.0/24 |
| 70 | Guest Wi-Fi | 192.168.70.0/24 |

## Key Features
- Department-wise network segmentation
- Inter-VLAN routing
- Automatic IP allocation using DHCP
- DNS and internal website
- Internet connectivity using NAT
- Guest network isolation using ACL
- SSH remote management
- Shared network printers

## Testing
- DHCP connectivity
- Inter-VLAN communication
- DNS resolution
- Web server access
- Internet connectivity
- NAT translations
- Guest network security
- SSH access

## Author
**Narmeen Ubaid**

Program: BE Software Engineering  
Course: Computer Networks Lab  
Project Type: Final Lab Project
