# Enterprise Network Topology & Security

**Tools & Technologies:** Cisco Packet Tracer, Multi-Area OSPF (Area 5), VLSM, Standard & Extended ACLs.

## 📌 Project Overview
This repository contains a fully functional simulated enterprise network connecting four distinct regions (Daerah A, B, C, D) with varying host requirements. The project demonstrates core Network Engineering skills, including IP Subnetting, dynamic routing, and traffic security enforcement.

## 🛠️ Key Implementations
- **VLSM Subnetting:** Efficient IP allocation based on host requirements (Daerah A: 1000 hosts, Daerah B: 2000 hosts, Daerah C: 300 hosts, Daerah D: 200 hosts) from a base network of `145.46.0.0/16`.
- **Multi-Area OSPF (Area 5):** Configured OSPF Process ID 1 across all routers for dynamic routing convergence.
- **Network Security (ACLs):**
  - *Standard ACL (Router 3):* Applied outbound to block specific hosts (PC 1 Daerah B) from reaching Area A.
  - *Extended ACL (Router 7):* Applied inbound to filter ICMP traffic from PC 1 Daerah D to PC 1 Daerah C, while permitting other traffic.
- **Application Layer Verification:** Successfully tested HTTP/Web access across the routed network.

## 📂 Repository Structure
- `index.html`: The web-based portfolio showcasing the project documentation, CLI verifications, and diagrams.
- `/images/`: Contains topology diagrams, CLI screenshots, and ping test results.

## 🚀 How to View
1. **Live Website:** View the deployed portfolio page here: [GitHub Pages Link](https://maria6787.github.io/enterprise-network-ospf-acl/)
2. **Simulation File:** Open the `.pkt` file in Cisco Packet Tracer (v8.2.1 or newer) to test the network connectivity and ACL rules.

## 🔍 Verification Summary
- **OSPF Neighbors:** All routers successfully formed `FULL` adjacencies in Area 5.
- **Routing Table:** Populated with learned OSPF routes (marked with 'O').
- **Security:** Verified that unauthorized pings result in `Request Timed Out`, while allowed traffic returns `Reply`.
