<h1 align="center"> Network-Engineering-CCNA-Labs </h1>


---


## Overview

Welcome to my **Network Engineering - Cisco CCNA Labs** repository!

This repository documents my hands-on networking practice, configurations, troubleshooting, and technical knowledge while studying Cisco CCNA.

The labs focus on building practical networking skills using **Cisco Packet Tracer** and **physical Cisco network devices**.


---

## Objectives

- Understand networking fundamentals and protocols.
- Configure Cisco routers and switches.
- Practice routing, switching, and wireless networking.
- Implement network security configurations.
- Develop network troubleshooting skills.
- Document practical labs with step-by-step instructions.


---


## Network Engineering Architecture Diagram

````mermaid

flowchart TD
    A["Cisco CCNA<br/>Network Engineering Labs"]

    A --> B["01. CCNA 1<br/>Introduction to Networks"]
    A --> C["02. CCNA 2<br/>Switching, Routing & Wireless Essentials"]
    A --> D["03. CCNA 3<br/>Enterprise Networking, Security & Automation"]

    B --> B1["Network Fundamentals"]
    B --> B2["OSI & TCP/IP Models"]
    B --> B3["IPv4, IPv6 & Subnetting"]
    B --> B4["Ethernet & Basic Configuration"]

    C --> C1["VLANs & Inter-VLAN Routing"]
    C --> C2["STP & EtherChannel"]
    C --> C3["DHCP & Static Routing"]
    C --> C4["Wireless LAN & Switch Security"]

    D --> D1["OSPF & Enterprise Networking"]
    D --> D2["ACLs, NAT & WAN"]
    D --> D3["Network Security"]
    D --> D4["Network Automation"]

    B1 --> E["Hands-on Network Labs"]
    C1 --> E
    D1 --> E

    E --> F["Cisco Packet Tracer & Physical Devices"]
    F --> G["Configure & Troubleshoot"]
    G --> H["Verify & Document on GitHub"]

    classDef main fill:#1e40af,stroke:#60a5fa,color:#ffffff
    classDef module fill:#164e63,stroke:#22d3ee,color:#ffffff
    classDef topic fill:#f1f5f9,stroke:#94a3b8,color:#0f172a
    classDef practice fill:#166534,stroke:#4ade80,color:#ffffff

    class A main
    class B,C,D module
    class B1,B2,B3,B4,C1,C2,C3,C4,D1,D2,D3,D4 topic
    class E,F,G,H practice

````




----

## CCNA Learning Modules

| Module | Description |
|---|---|
| [01. CCNA 1 — Introduction to Networks](01.%20CCNA1-Introduction-to-Networks/) | Networking fundamentals, IPv4/IPv6 addressing, Ethernet, and basic network configuration. |
| [02. CCNA 2 — Switching, Routing, and Wireless Essentials](02.%20CCNA2-Switching-Routing-and-Wireless-Essentials/) | VLANs, STP, EtherChannel, DHCP, routing, switching, and wireless networking. |
| [03. CCNA 3 — Enterprise Networking, Security, and Automation](03.%20CCNA3-Enterprise-Networking-Security-and-Automation/) | Enterprise routing, network security, troubleshooting, and automation concepts. |



---


## Technologies and Tools

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation and configuration |
| Cisco IOS CLI | Router and switch administration |
| Cisco Routers | Routing and network connectivity |
| Cisco Switches | LAN switching and VLAN management |
| Physical Network Devices | Hands-on configuration and testing |
| GitHub | Lab documentation and version control |


---


## Networking Skills

The learning scope includes:

- **Network Fundamentals:** OSI, TCP/IP, IPv4, IPv6, and subnetting.
- **Switching:** VLANs, trunking, STP, and EtherChannel.
- **Routing:** Static routing and dynamic routing concepts.
- **Network Services:** DHCP, DNS, and network management.
- **Network Security:** Port Security, SSH, and access controls.
- **Wireless Networking:** Wireless routers, access points, and WLAN configuration.
- **Troubleshooting:** Connectivity testing and Cisco verification commands.


---


## Lab Documentation

Each practical lab aims to include:

1. **Objectives**: Understand the lab requirements.
2. **Topology**: Identify devices and network connections.
3. **Configuration**: Configure network devices step by step.
4. **Verification**: Test and verify network functionality.
5. **Troubleshooting**: Identify and resolve configuration issues.
6. **Results**: Document the outcome of the lab.


---



## Learning Progress

This repository is continuously updated as I complete additional CCNA labs and improve my networking knowledge.

The goal is to build a practical network engineering portfolio through consistent hands-on learning and technical documentation.


---


## Author

**Nin Kanong (k4n0ng)**

Network Engineering & Security | Cybersecurity

**GitHub:** [Nin-Kanong](https://github.com/Nin-Kanong)
