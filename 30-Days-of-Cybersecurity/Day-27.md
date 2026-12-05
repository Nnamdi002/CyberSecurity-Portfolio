# Day 27/30 — Networking Basics II: Complete Class Revision

**Date:** 5 December 2026  
**Academy:** TS Academy  
**Tutor:** Favour Onoko  
**Module:** Networking and Threat Fundamentals  
**Lesson:** Networking Basics II — How a Network Works and How Attackers Exploit Them  
**Activity:** Comprehensive Class Revision

---

## Introduction

For Day 27 of my cybersecurity learning challenge, I revisited the Networking Basics II lesson delivered by Favour Onoko at TS Academy.

The lesson focused on how computer networks operate, the protocols that enable communication, the threats that exploit networking weaknesses, and the security controls organisations use to protect their systems.

This documentation follows the class presentation, covering the concepts, examples, classroom exercises and security scenarios introduced during the lesson.

---

# Part 1: Class Recap and Agenda

## Slide 1 — Networking Basics II

**Lesson Title:** Networking Basics II

**Subtitle:** How a Network Works and How Attackers Exploit Them

The lesson builds on Networking Basics I and introduces additional networking and network-security concepts.

## Slide 2 — Previous Class Recap

The class began with four revision questions:

**Question 1: What is a LAN?**

LAN stands for Local Area Network. It connects devices within a limited geographical area, such as a home, school or office.

**Question 2: What are the network media types?**

The previous lesson introduced wired and wireless transmission media.

Wired examples include copper and fibre-optic cables, while wireless communication uses electromagnetic signals, such as Wi-Fi.

**Question 3: What is the fourth layer of the OSI model?**

The Transport Layer.

It handles end-to-end communication and includes protocols such as TCP and UDP.

**Question 4: What is a MAC address?**

A Media Access Control address is an identifier associated with a network interface and used in local network communication.

These were recap questions from Networking Basics I. The explanations above are included as revision notes.

## Slide 3 — Class Agenda

The six main topics outlined in the lesson were:

1. Subnetting
2. Ports and Port Numbers
3. Network Protocols
4. Common Network Threats
5. Firewalls, IPS, IDS and VPNs
6. Defence-in-Depth Strategy

---

# Part 2: Subnetting and Network Security

## Slide 4 — Understanding Subnetting

A **subnet**, or subnetwork, is a smaller network created from a larger network.

Subnetting divides a larger network into organised, manageable sections.

It also determines which bits of an IP address represent the network and which represent the host.

### Why Is Subnetting Important?

The class identified four main benefits.

**Organisation:** Devices performing similar functions can be grouped logically.

**Performance:** Subnetting can reduce network congestion by limiting broadcast traffic.

**Security:** Sensitive systems can be separated from devices requiring less access.

**Troubleshooting:** Dividing a network into sections can make problems easier to locate.

### IP Address and Subnet Mask Example

The presentation used:

- IP Address: `192.168.1.50`
- Subnet Mask: `255.255.255.0`
- CIDR Notation: `/24`
- Network Portion: `192.168.1`
- Host Portion: `50`

For this example, the network address is `192.168.1.0/24`.

A `/24` subnet mask means the first 24 bits identify the network, leaving eight bits for the host portion.

### Organisational Example

The slides described a company with 500 employees.

Rather than placing every employee and device on one large network, the company could separate its departments into smaller networks.

Examples included Finance, Marketing, IT and Guest Wi-Fi.

This arrangement can improve network organisation and make it easier to apply different access controls.

### Default Gateway

The presentation also introduced the default gateway.

A default gateway is typically the IP address of a router interface on the local network.

It provides a path for devices to communicate with destinations outside their local subnet.

## Slide 5 — Subnetting for Security

Subnetting can establish network boundaries.

When devices need to communicate across different subnets, traffic generally passes through a router or Layer 3 device, where security policies can be enforced.

### Scenario A: Without Network Segmentation

The class described a network containing guest Wi-Fi, employee computers and financial servers.

All the devices are connected without appropriate separation.

If an attacker compromises a device on the guest network, the lack of segmentation could make it easier to reach sensitive financial systems.

The presentation illustrates this as a situation where one breach could expose the entire network.

### Scenario B: With Network Segmentation

The class proposed separating devices into three network sections.

| Network | Example IP Range | Access Requirements |
|---|---|---|
| Guest Wi-Fi | `192.168.10.x` | Internet-only access |
| Employee Computers | `192.168.20.x` | Access to authorised internal resources |
| Finance Servers | `192.168.30.x` | Restricted and monitored access |

Firewalls between these networks can determine which types of communication are permitted.

An attacker who compromises guest Wi-Fi would need to bypass additional security controls before reaching the Finance network.

### Real-World Applications

The lesson connected network segmentation to regulated environments.

**PCI DSS:** Payment card security requirements can involve segmenting systems that process or store cardholder data.

**Healthcare:** Networks containing sensitive patient information may use segmentation to restrict access and support compliance with applicable privacy and security requirements.

The slides referenced HIPAA as a healthcare-related example.

### Security Lesson

Subnetting helps create network boundaries, but subnetting alone does not guarantee security.

Appropriate firewall rules, routing restrictions and access controls are needed to enforce those boundaries.

## Slide 6 — Interactive Exercise: Designing a Medical Clinic Network

The class presented a practical network-design scenario.

### Scenario

I am asked to imagine being the IT manager of a small medical clinic.

The clinic has the following resources:

- 15 staff computers
- 5 billing computers that handle patient payment information
- 3 connected medical devices, including heart monitors and diagnostic equipment
- Guest Wi-Fi for patients in the waiting room

### Questions from the Presentation

**Question 1:** How many subnets would you create, and what devices would each contain?

**Question 2:** Which subnet requires the most protection, and why? Consider PCI DSS and HIPAA-related security concerns.

**Question 3:** Should the guest Wi-Fi network communicate with any other subnet? Explain.

**Question 4:** If a staff computer needs to send data to the billing subnet, what must that traffic pass through?

### Example Design for Revision

One possible starting design is to create four network segments.

| Subnet | Devices | Suggested Security Approach |
|---|---|---|
| Staff | 15 staff computers | Access only to approved work resources |
| Billing | 5 billing computers | Restricted access to payment systems |
| Medical Devices | 3 medical devices | Strictly limited communication |
| Guest Wi-Fi | Patient devices | Isolated internet access |

Billing and medical-device systems both require strong protection, although their risks differ.

Billing systems handle sensitive financial information, while connected medical devices may support patient care and require particular attention to safety and availability.

Guest Wi-Fi should not have direct access to internal systems.

Traffic between staff computers and the billing subnet should pass through authorised routing and firewall controls.

**Documentation note:** This is an example interpretation of the classroom task, not a network I personally configured.

---

# Part 3: Network Transmission and Ports

## Slide 7 — Network Transmission Classifications

The lesson introduced three network transmission methods.

### Unicast

Unicast involves transmitting data from a single source to one destination.

For example, a computer sending information directly to another computer.

### Multicast

Multicast involves transmitting data from one source to a selected group of recipients.

It allows data to be distributed to multiple interested devices.

### Broadcast

Broadcast involves transmitting information to all devices within the relevant broadcast domain.

Broadcasting is commonly used for certain local network discovery and communication processes.

### Comparison

| Method | Communication Pattern |
|---|---|
| Unicast | One sender to one destination |
| Multicast | One sender to a selected group |
| Broadcast | One sender to all devices in a broadcast domain |

## Slide 8 — Ports and Port Numbers

Ports are logical communication endpoints used to identify services and applications.

The class described them as virtual doors that allow different applications to communicate over a network.

### IP Address and Port Analogy

The presentation used a building analogy:

**IP Address = Building Address**

**Port Number = Apartment Number**

For example:

`192.168.1.10:80`

Here, `192.168.1.10` identifies the network address, while `80` identifies the destination service port.

The lesson referenced 65,535 as the highest port number.

Port numbers range from `0` through `65535`, with TCP and UDP each having their own port-number space.

### Common Ports and Services

| Port | Service | Function |
|---|---|---|
| 20/21 | FTP | Traditional file transfer |
| 25 | SMTP | Email transmission |
| 53 | DNS | Domain name resolution |
| 22 | SSH | Secure remote access |
| 80 | HTTP | Web communication |
| 443 | HTTPS | Encrypted web communication |
| 23 | Telnet | Unencrypted remote terminal access |

The slides also referenced SFTP as a secure file-transfer alternative.

SFTP normally operates over SSH and commonly uses port 22.

### Cybersecurity Relevance

Knowledge of ports helps with firewall configuration, network troubleshooting, service identification and security monitoring.

An unnecessarily exposed service can create an additional opportunity for attack.

---

# Part 4: Network Protocols

## Slide 9 — What Is a Network Protocol?

A network protocol is a set of rules that determines how devices format, transmit and receive information.

Protocols allow different devices and systems to communicate consistently.

### Human Language Analogy

The presentation compared networking protocols to human communication.

People need to understand the same language, follow grammar rules and coordinate when speaking.

Computers similarly need shared protocols, agreed data formats and methods for coordinating transmission.

### Protocols Introduced

The class listed:

- Address Resolution Protocol (ARP)
- Internet Protocol (IP)
- Transmission Control Protocol (TCP)
- User Datagram Protocol (UDP)
- Dynamic Host Configuration Protocol (DHCP)
- File Transfer Protocol (FTP)
- Post Office Protocol Version 3 (POP3)

Each protocol performs a different communication function.

## Slide 10 — Address Resolution Protocol (ARP)

ARP helps devices on an IPv4 local network discover the MAC address associated with a known IP address.

This allows a device to determine the local link-layer destination required to send an Ethernet frame.

### Classroom Example

The presentation used these values:

**Target IP:** `141.23.56.23`

**Requesting Device IP:** `141.23.56.48`

**Example MAC Address:** `A4:6E:F4:59:83:AB`

### How ARP Works

**Step 1 — ARP Request**

The requesting device broadcasts a message asking which device owns the target IP address.

The example in the slide reads:

"Who has 141.23.56.23? Reply to me 141.23.56.48"

**Step 2 — ARP Reply**

The device associated with the requested IP address responds with its MAC address.

The slide uses:

"I have 141.23.56.23! My MAC is A4:6E:F4:59:83:AB"

**Step 3 — ARP Cache**

The sender stores the IP-to-MAC mapping in its ARP table.

**Step 4 — Frame Delivery**

The sender can then use the resolved MAC address for local frame delivery.

### Connection to Cybersecurity

Understanding ARP provides a foundation for studying local network communication and ARP spoofing attacks.

## Slide 11 — Domain Name System (DNS)

DNS stands for **Domain Name System**.

It allows computers to find network addresses associated with human-readable domain names.

The presentation described DNS as the internet's phone book.

### Classroom Example

The slides used:

- Domain Name: `www.google.com`
- Example IP Address: `142.250.190.78`

The purpose of the example was to illustrate how a familiar domain name can be resolved to a numerical IP address.

The exact address associated with a domain can change over time.

### Why DNS Exists

People usually find names easier to remember than long numerical addresses.

DNS allows users to access websites without memorising their IP addresses.

### DNS Security Risks

The class introduced **DNS spoofing** and **DNS poisoning**.

These attacks involve manipulating DNS information to make users connect to unintended destinations.

For example, someone might type the address of their bank but be redirected towards a fraudulent website.

### DNS Availability

The slides also explained that DNS failures can prevent users from reaching websites even when the web servers themselves are still functioning.

### DNS Resolver Examples

The presentation identified:

| Provider | Public Resolver IP |
|---|---|
| Google | `8.8.8.8` |
| Cloudflare | `1.1.1.1` |
| Internet Service Provider | Provider-specific |

Understanding DNS is important for investigating network connectivity problems and suspicious domain activity.

## Slide 12 — TCP vs UDP

The class compared Transmission Control Protocol and User Datagram Protocol.

### Transmission Control Protocol (TCP)

TCP is a connection-oriented transport protocol designed to support reliable, ordered data delivery.

The lesson introduced the TCP three-way handshake.

### TCP Three-Way Handshake

1. **SYN:** The client requests a connection.
2. **SYN-ACK:** The server acknowledges the request.
3. **ACK:** The client acknowledges the server.

Once the handshake is completed, the connection is established.

### Closing a TCP Connection

The presentation introduced a commonly illustrated four-message FIN/ACK termination sequence.

This involves the participating systems coordinating the closure of a TCP connection.

### User Datagram Protocol (UDP)

UDP is a connectionless transport protocol.

The slides highlighted three characteristics:

- It does not require a connection setup before sending data.
- It has relatively low overhead, which can support timely transmission.
- It does not guarantee successful delivery.

### Comparison

| Feature | TCP | UDP |
|---|---|---|
| Connection Setup | Required | Not required |
| Reliability | Reliable delivery mechanisms | No built-in delivery guarantee |
| Ordering | Ordered byte-stream delivery | No ordering guarantee |
| Typical Uses | Web connections, file transfers | DNS queries, real-time applications |

Both protocols are important because different applications have different communication requirements.

## Slide 13 — Dynamic Host Configuration Protocol (DHCP)

DHCP allows network devices to obtain IP addresses and other configuration information automatically.

It reduces the need for manually assigning network settings to every device.

### The DORA Process

The lesson introduced the four stages of DHCP address allocation.

**D — Discover**

Client: "I need an IP!"

The client searches for an available DHCP server.

**O — Offer**

Server: "Here's 192.168.1.50"

The server offers an available IP address and related configuration information.

**R — Request**

Client: "I'll take it"

The client requests the offered configuration.

**A — Acknowledge**

Server: "It's yours!"

The server confirms the allocation.

### DHCP Lease

The class explained that DHCP allocations are usually provided for a limited period called a lease.

The client may need to renew its lease to continue using the assigned configuration.

### Cybersecurity Relevance

Understanding DHCP is useful when troubleshooting unexpected IP assignments or investigating unauthorised network services.

---

# Part 5: Common Network Threats

## Slide 14 — Network Threats

The class introduced four common network threat categories.

These threats exploit different aspects of network communication.

### 1. Denial-of-Service (DoS) and Distributed Denial-of-Service (DDoS)

**Goal:** Make a system or service unavailable to legitimate users.

**Method:** Overwhelm the target with more traffic or requests than it can handle.

A DDoS attack uses multiple distributed sources.

### 2. Spoofing

**Goal:** Pretend to be another device, address or trusted identity.

**Method:** Forge identifying information.

Examples include falsifying IP addresses, email headers and other identifiers.

### 3. Sniffing

**Goal:** Observe or capture network traffic.

**Method:** Capture packets as they travel across a network.

Packet capture is also used legitimately by administrators and cybersecurity professionals for troubleshooting and monitoring.

### 4. Man-in-the-Middle (MITM)

**Goal:** Intercept communication between two parties.

**Method:** Position the attacker between communicating systems and potentially relay, observe or modify exchanged information.

### Threat Comparison

| Threat | Main Objective |
|---|---|
| DoS/DDoS | Disrupt availability |
| Spoofing | Impersonate a trusted source |
| Sniffing | Capture network communications |
| MITM | Intercept or potentially alter communications |

---

# Part 6: Network Defence Mechanisms

## Slide 15 — Firewalls

A firewall is a security control that filters network traffic according to predefined rules.

Firewalls can operate at different points within a network and may inspect different characteristics of traffic.

### How Firewalls Work

The presentation identified these functions:

- Filter traffic according to configured rules.
- Allow or deny connections based on IP addresses, ports and protocols.
- Block unauthorised traffic.
- Record relevant security events.

### Types of Firewalls

**Stateless or Packet-Filtering Firewall**

Applies filtering rules based on packet information without maintaining full connection state.

**Stateful Firewall**

Tracks connection state when evaluating traffic.

**Third-Generation Firewall**

The slides list this category separately. Firewall-generation terminology varies, and the presentation does not provide a detailed definition for it.

**Next-Generation Firewall (NGFW)**

May provide additional application awareness, inspection and advanced security capabilities.

### Firewall Use Cases

The lesson identified three uses:

**Perimeter Defence:** Filtering traffic at the boundary of a network.

**Inter-Zone Segmentation:** Controlling traffic between different network sections.

**Outbound Filtering:** Restricting traffic leaving a network.

### Network Firewall vs Host Firewall

| Firewall | Main Purpose |
|---|---|
| Network Firewall | Protects network boundaries or segments |
| Host Firewall | Protects an individual computer or device |

### Example Firewall Rules

The slides illustrated rules such as:

- Allow HTTP traffic on port 80.
- Allow HTTPS traffic on port 443.
- Block other incoming traffic unless explicitly permitted.
- Allow SSH access on port 22 only from approved administrator IP addresses.

These examples demonstrate how firewall policies can restrict exposure to network services.

## Slide 16 — Intrusion Detection System and Intrusion Prevention System

### Intrusion Detection System (IDS)

An IDS monitors activity and generates alerts when it detects potential threats.

### IDS Detection Methods

**Signature-Based Detection:** Compares activity against known attack patterns.

**Anomaly-Based Detection:** Looks for activity that differs from expected behaviour.

**Logging:** Records suspicious or relevant events for investigation.

The presentation describes an IDS as primarily passive because it detects and alerts rather than directly blocking traffic.

### Intrusion Prevention System (IPS)

An IPS combines threat detection with prevention capabilities.

The slides described possible responses such as:

- Automatically responding to detected threats.
- Dropping malicious packets.
- Blocking identified attacker IP addresses.
- Interrupting suspicious traffic.

### IDS vs IPS

| Feature | IDS | IPS |
|---|---|---|
| Detection | Yes | Yes |
| Alerts | Yes | Yes |
| Automatic Blocking | Not its primary function | Supported |
| Main Role | Monitoring | Prevention |
| Typical Behaviour | Passive | Active |

The main distinction is that IDS focuses on detection, while IPS can actively prevent certain detected threats.

## Slide 17 — Virtual Private Networks (VPNs)

VPN stands for **Virtual Private Network**.

The presentation introduced VPN technology as a method of providing protected communication and remote access between networks.

### VPN Structure

A user installs or uses a VPN client.

The VPN client connects to a VPN server and authenticates the user where required.

A protected connection is then established.

### How VPNs Work

The slides explained that a VPN:

1. Creates an encrypted tunnel over a public network.
2. Can conceal the client's original public IP address from internet destinations.
3. Routes selected traffic through the VPN server.
4. Can protect communication over less trusted networks, including public Wi-Fi.

### VPN Use Cases

**Remote Work:** Employees accessing an organisation's internal systems.

**Public Wi-Fi Protection:** Encrypting traffic between a device and the VPN endpoint.

**Geographical Access:** Routing traffic through servers in different locations.

### Important Security Consideration

A VPN protects traffic within the scope of its tunnel, but it does not provide complete anonymity or protect against every type of cyberattack.

---

# Part 7: Defence in Depth

## Slide 18 — Defence-in-Depth Strategy

Defence in Depth involves using several security controls together.

The principle is that if one security layer fails, other layers can continue providing protection.

The presentation emphasised that no single security measure is sufficient for every threat.

### Layer 1: Policies and People

Examples:

- Security awareness training
- Acceptable-use policies
- Background checks

This layer focuses on organisational procedures and the people who interact with technology.

### Layer 2: Physical Security

Examples:

- Locked doors
- Identification badges
- Security cameras
- Physical access controls
- Secure server rooms

This layer protects buildings, equipment and other physical assets.

### Layer 3: Perimeter Security

Examples:

- Firewalls
- VPNs
- Email filtering
- Demilitarised zones (DMZs) for public-facing servers

This layer helps control access at network boundaries.

### Layer 4: Network Security

Examples:

- Subnetting
- IDS and IPS
- Network monitoring

This layer protects communication and restricts access between network resources.

### Layer 5: Endpoint Security

Examples:

- Antivirus software
- Endpoint Detection and Response (EDR)
- Host firewalls
- Security patching

This layer protects computers and other network-connected devices.

### Layer 6: Application Security

Examples:

- Secure coding
- Application updates
- Input validation
- Web Application Firewalls (WAFs)

This layer reduces the risk of attackers exploiting software vulnerabilities.

### Layer 7: Data Security

Examples:

- Encryption at rest
- Encryption in transit
- Backups

This layer focuses on protecting information and supporting recovery.

## Slide 19 — Defence in Depth in Action

### Classroom Scenario: Phishing Attack

The presentation described an attacker sending phishing emails to 100 employees.

The purpose of the example was to demonstrate how different security layers could work together to stop an attack.

### Stage 1 — Email Filtering

The attacker sends 100 phishing emails.

The email filter blocks 90% of them.

**Result:** Ten emails reach employee inboxes.

### Stage 2 — Security Awareness

Eight trained employees recognise and report the phishing messages.

**Result:** Two employees click the malicious link.

### Stage 3 — Web Filtering

A web filter blocks access to a known malicious website.

**Result:** One employee reaches the malicious destination.

### Stage 4 — Endpoint Protection

Antivirus software detects and blocks the attempted malware download.

**Result:** The illustrated attack is stopped at that stage for the affected employee.

### Stage 5 — Endpoint Detection and Response

The presentation also considers what might happen if malware bypassed antivirus protection.

EDR could detect unusual behaviour and isolate the affected computer.

### Stage 6 — Network Segmentation

If malware executes, appropriate network segmentation could restrict its movement to other sections of the organisation.

Sensitive systems would have additional access barriers.

### Stage 7 — Backups

If ransomware encrypts files, clean and accessible backups could support recovery.

### Overall Classroom Result

In the example presented, the combined security controls prevent data loss.

This scenario demonstrates how multiple layers can catch or contain threats that pass through earlier defences.

The numbers and outcomes are illustrative classroom assumptions, not measured results from a real incident.

---

# Part 8: Revision and Cybersecurity Connections

## Comparing Key Networking Concepts

| Concept | What It Does | Cybersecurity Importance |
|---|---|---|
| Subnetting | Divides a network into smaller sections | Supports segmentation |
| Ports | Identify network services | Helps control service exposure |
| ARP | Resolves local IPv4 addresses to MAC addresses | Supports understanding of local network attacks |
| DNS | Resolves domain names | Important for detecting suspicious redirection |
| TCP | Provides reliable transport | Helps explain connection behaviour |
| UDP | Provides connectionless transport | Important for understanding different traffic patterns |
| DHCP | Assigns network configurations automatically | Helps investigate addressing problems |
| Firewall | Filters traffic | Restricts unauthorised communication |
| IDS | Detects suspicious activity | Supports monitoring and investigation |
| IPS | Detects and blocks certain threats | Supports automated prevention |
| VPN | Provides protected network communication | Supports secure remote connectivity |
| Defence in Depth | Combines multiple security controls | Reduces reliance on a single defence |

## Connection to the CIA Triad

### Confidentiality

Network segmentation, access controls, encryption and secure remote access can help prevent unauthorised disclosure of information.

### Integrity

Security monitoring, access restrictions and protective controls can help reduce unauthorised modification of data.

### Availability

Defensive network controls, monitoring and recovery procedures help maintain or restore access to important systems and services.

## Personal Learning Reflection

Revisiting this lesson helped me understand the relationship between how networks communicate and how organisations protect them.

Subnetting showed me why it is important to separate systems according to their functions and security requirements.

Learning about ports and protocols helped me understand that network communication follows defined rules and that different applications rely on different services.

The distinction between TCP and UDP helped me appreciate why different kinds of communication require different approaches to delivery.

I also found the comparison between IDS and IPS useful because it introduced me to the difference between identifying threats and taking action to prevent them.

The Defence-in-Depth scenario connected several topics from the lesson and demonstrated why layered protection is important.

As a beginner, I am continuing to develop my understanding of these concepts before moving into more advanced networking and security activities.

## Areas for Further Practice

My future practical learning goals include:

1. Calculating basic subnets and identifying network addresses.
2. Recognising commonly used networking ports.
3. Understanding how ARP and DNS operate.
4. Practising basic network troubleshooting commands.
5. Exploring firewall rules in an authorised lab.
6. Learning how IDS and IPS alerts are generated.
7. Investigating how network segmentation is configured.
8. Exploring defensive security tools in controlled environments.

---

# Part 9: Closing Slides

## Slide 20 — Any Questions?

The presentation ends its teaching content with an invitation for questions.

This section provides an opportunity to clarify the concepts discussed throughout the lesson.

## Slide 21 — Thank You

The final slide thanks participants for attending the session.

---

# Learning Resource

**TS Academy**

**Course:** Cybersecurity — Aurora

**Lesson:** Networking Basics II — How a Network Works and How Attackers Exploit Them

**Tutor:** Favour Onoko

---

## Conclusion

Networking Basics II covered the relationship between network organisation, communication protocols, potential threats and defensive security measures.

Through the lesson, I explored how subnetting can support network segmentation, how ports and protocols enable communication, and how attackers may misuse network functionality.

I also learned about tools such as firewalls, IDS, IPS and VPNs, alongside the importance of using multiple security controls through Defence in Depth.

This revision supports my progress through the Networking and Threat Fundamentals module of my cybersecurity training at TS Academy.

**Day 27/30 — Comprehensive Networking Basics II Revision**
