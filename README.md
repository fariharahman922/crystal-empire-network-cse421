# Crystal Empire Network – CSE 421 Networking Project

This repository contains a comprehensive networking project developed for **CSE 421 (Computer Networks)**. The project simulates a secure and efficient communication network across the fictional **Crystal Empire of AURORIA**, implementing real-world networking concepts using **Cisco Packet Tracer**.

---

## Project Overview

The network connects multiple regions of the Crystal Empire:

- **Solar Palace** – Emperor Solaris’ residence  
- **Neon Hills** – Tech Sages and core servers  
- **Glacier Fields** – Frost Farmers  
- **Storm Harbor** – Sky Pirates’ isolated base  
- **Titan Valley** – Stone Giants’ residence  
- **Aurora Ridge** – Princess Lumina’s flying race location  

The project ensures secure and reliable communication, following strict rules on subnetting, IP allocation, routing, and service accessibility.

---

## Features

- Each location implemented as a separate LAN connected through routers  
- VLSM subnetting with unique subnetwork assignment  
- Static and dynamic routing:
  - Recursive static route: Solar Palace ↔ Neon Hills  
  - Direct static route: Neon Hills ↔ Titan Valley  
  - RIP v2 dynamic routing for remaining connections  
- DHCP server in Neon Hills for Glacier Fields and Aurora Ridge  
- Neon Hills hosts:
  - Web Server (www.auroria.net)  
  - DNS Server  
  - Email Server (restricted to Solar Palace, Neon Hills, Titan Valley)  
- Floating static route implemented  
- End-to-end connectivity verified with ping  

---

## Network Specifications

- IP addresses derived from student ID with /16 prefix and VLSM  
- Minimum two end devices per location  
- Servers and services accessible according to network rules  
- Static and dynamic routing ensures efficient traffic flow  

---

## Technologies Used

- **Cisco Packet Tracer**  
- Routers, switches, servers, and end devices  
- Static & dynamic routing (RIP v2)  
- DHCP, DNS, and Email server configuration  

---

## How to Run

1. Open the `.pkt` file in Cisco Packet Tracer  
2. Verify IP addresses and subnetting using device CLI  
3. Test connectivity using `ping` commands between devices  
4. Access the web server using `www.auroria.net`  
5. Verify email delivery among Solar Palace, Neon Hills, and Titan Valley  

---

## Deliverables

- Packet Tracer `.pkt` file  
- Network topology diagram with all labels and network addresses  
- PDF document including:
  - VLSM tree  
  - IP address table  
  - Configuration commands for all routers  
- Work distribution among group members  

---

## Learning Outcomes

- Designing enterprise networks with multiple LANs and subnets  
- Implementing VLSM subnetting and IP address planning  
- Configuring DHCP, DNS, Web, and Email servers  
- Implementing static and dynamic routing protocols  
- Ensuring network security and service accessibility  

---

## Author

Fariha Rahman  
Department of CSE, BRAC University  

---

## Future Improvements

- Add encryption and VPN tunnels for secure communication  
- Support multiple concurrent clients and locations  
- Automate server management and monitoring  
- Implement redundant routing with multiple floating static routes
