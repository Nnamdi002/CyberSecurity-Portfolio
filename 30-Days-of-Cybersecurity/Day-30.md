# Day 30/30 — Cisco Packet Tracer and Completing My Cybersecurity Learning Challenge

**Date:** 8 December 2026  
**Academy:** TS Academy  
**Tutor:** Favour Onoko  
**Module:** Networking and Threat Fundamentals  
**Topic:** Cisco Packet Tracer Practical Walkthrough  
**Challenge:** 30 Days of Learning

## Overview

Today marks the final day of my 30 Days of Learning Challenge with TS Academy.

For Day 30, I explored the Cisco Packet Tracer practical walkthrough, which introduced network simulation, device connections, IP configuration, connectivity testing, DNS and routing.

The exercises helped connect the networking concepts from our previous classes with how computer networks can be designed and tested.

## 1. Introduction to Cisco Packet Tracer

Cisco Packet Tracer is a network simulation tool used to design, configure and test computer networks in a virtual environment.

The walkthrough introduced the Packet Tracer interface, adding devices and cables, configuring network settings and understanding the difference between the Logical and Physical workspaces.

**Logical Workspace:** Displays how devices are connected and communicate.

**Physical Workspace:** Represents the physical organisation and placement of networking equipment.

## 2. Exercise One — Connecting PCs Using a Hub

The first exercise introduced a basic network consisting of two PCs and a hub.

### Activities Covered

1. Add two PCs.
2. Add a hub.
3. Connect the PCs using copper straight-through cables.
4. Configure static IP addresses.
5. Check that the connection indicators turn green.
6. Test communication using `ping`.
7. Observe packet movement in Simulation Mode.

### What the Exercise Demonstrates

A hub repeats incoming traffic to its other ports rather than intelligently forwarding it only to the intended destination.

This can create unnecessary traffic and expose transmitted information to other connected devices.

The exercise illustrates why hubs are generally less efficient and less secure than modern switches.

## 3. Exercise Two — Building a Simple LAN

The second exercise focused on building a Local Area Network using a Cisco 2960 switch.

### Network Components

- Two PCs
- One laptop
- One printer
- One Cisco 2960 switch
- Copper straight-through cables

### Activities Covered

The walkthrough involved connecting the devices, configuring their IP addresses and testing communication by pinging from PC1 to Laptop0.

### What the Exercise Demonstrates

Devices within the same IP subnet can communicate over a switch when their network settings and connections are configured correctly.

Unlike a hub, a switch uses learned MAC addresses to forward ordinary unicast traffic towards the appropriate destination port.

This improves network efficiency.

## 4. Exercise Three — Adding a DNS Server

The third exercise introduced a server to demonstrate DNS functionality.

### Activities Covered

1. Add a server to the network.
2. Assign the server an IP address on the appropriate subnet.
3. Test connectivity to the server.
4. Enable the DNS service on the server.
5. Configure DNS settings on the client devices as needed.
6. Test name resolution using a device's browser.

### Understanding DNS

DNS stands for Domain Name System.

It translates domain names into IP addresses, allowing users to locate services without memorising numerical addresses.

For DNS name resolution to work, the client needs access to a DNS server that contains or can resolve the requested record.

This exercise connects to my earlier TryHackMe learning on DNS in Detail.

## 5. Exercise Four — Connecting Two Networks Using a Router

The final exercise demonstrated how a router connects devices on different IP networks.

### Network Configuration

The walkthrough used a Cisco 1941 router connected to two network segments.

| Setting | Network A | Network B |
|---|---|---|
| Network Address | `192.168.1.0/24` | `192.168.2.0/24` |
| Router Interface | GigabitEthernet0/0 | GigabitEthernet0/1 |
| Gateway Address | `192.168.1.1` | `192.168.2.1` |
| Subnet Mask | `255.255.255.0` | `255.255.255.0` |

### Router Configuration Commands

The walkthrough provided the following configuration sequence for the first interface:

```text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
```

The second interface uses the corresponding network configuration:

```text
interface gigabitEthernet 0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
```

The `no shutdown` command enables the router interface administratively.

### Configuring the Default Gateway

Devices on Network A should use `192.168.1.1` as their default gateway.

Devices on Network B should use `192.168.2.1`.

The default gateway allows devices to send traffic towards destinations outside their local subnet.

### Connectivity Tests

The walkthrough introduced several tests:

| Test | Expected Result |
|---|---|
| Ping between devices on Network A | Successful when configured correctly |
| Ping between devices on Network B | Successful when configured correctly |
| Ping from Network A to Network B | Successful when routing and gateways are configured |
| Remove a required default gateway and ping the other network | Expected to fail in the demonstrated setup |

Simulation Mode can be used to observe how packets travel between connected devices.

## 6. Connection to Cybersecurity

The Packet Tracer walkthrough connects to several cybersecurity concepts.

**Network Visibility:** Understanding how devices communicate helps with monitoring and troubleshooting.

**IP Addressing:** Correct addressing is necessary for network communication and segmentation.

**Switching:** MAC-based forwarding supports local network communication.

**Routing:** Routers connect separate IP networks.

**DNS:** Name resolution helps devices locate network services.

**Network Security:** Understanding network connections provides a foundation for configuring firewalls, segmentation and access controls.

## 7. My 30-Day Learning Journey

Over the past 30 days, I have explored several foundational areas of cybersecurity.

| Learning Area | Topics Explored |
|---|---|
| Cybersecurity Fundamentals | CIA Triad, AAA, threats, vulnerabilities and ethics |
| Social Engineering | Phishing, vishing and security awareness |
| Risk Management | Risk identification, assessment and treatment |
| Windows | System tools, user accounts, permissions and security features |
| Linux | File systems, commands, ownership and permissions |
| Networking | OSI, TCP/IP, IP addressing, ports, DNS and protocols |
| Network Security | Firewalls, IDS/IPS, VPNs and Defence in Depth |
| Practical Learning | TryHackMe, knowledge assessments and case-study research |
| Network Simulation | Cisco Packet Tracer walkthrough |

## 8. Activities and Achievements

Some important activities during the challenge included:

**TryHackMe Learning:** Exploring computer fundamentals, operating systems, Windows, Linux, networking and DNS.

**TS Academy Knowledge Assessment:** Achieving a score of 100% (10/10) in a foundational cybersecurity quiz.

**McKesson Data Breach Case Study:** Researching a reported social engineering attack and its potential impact on sensitive healthcare information.

**GitHub Documentation:** Maintaining daily records of my cybersecurity learning and progress.

**Networking Classes:** Studying how networks operate and the controls used to defend them.

## 9. Personal Reflection

Completing this challenge has helped me develop a stronger foundation in cybersecurity.

When I started, many technical terms and concepts were unfamiliar. Through classroom lessons, independent study and practical learning resources, I gradually began to understand how different areas of cybersecurity connect.

I now have a better appreciation of operating systems, networking, security awareness and the importance of protecting information.

I also recognise that theoretical understanding is only part of the learning process.

My next priority is to build more practical experience and become more confident using cybersecurity tools.

## 10. My Next Learning Goals

After completing this challenge, I plan to focus on:

- Practising Linux commands and system administration.
- Building and testing networks in Cisco Packet Tracer.
- Improving my understanding of IP addressing and subnetting.
- Continuing beginner-friendly TryHackMe exercises.
- Exploring security monitoring and incident response.
- Developing more practical projects for my GitHub portfolio.

## Learning Resource

**TS Academy — Cisco Packet Tracer Practical Walkthrough**  
**Tutor:** Favour Onoko

## Conclusion

The 30 Days of Learning Challenge has provided me with an introduction to cybersecurity and helped me develop a more structured learning habit.

Day 30 focused on bringing networking concepts together through Cisco Packet Tracer.

Although the challenge has ended, I intend to continue learning, practising and documenting my progress as I develop my cybersecurity skills.

---

**Day 30/30 — Learning Challenge Completed**
