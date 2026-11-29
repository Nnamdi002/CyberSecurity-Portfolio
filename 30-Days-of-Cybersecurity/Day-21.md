# Day 21/30 — TryHackMe: Introductory Networking

**Date:** 29 November 2026  
**Academy:** TS Academy  
**Learning Platform:** TryHackMe  
**Room:** Introductory Networking  
**Module:** Networking and Threat Fundamentals

## Overview

Today, I continued learning about computer networking through the *Introductory Networking* room on TryHackMe.

This activity built on our recent TS Academy Networking Basics class and helped reinforce my understanding of how data travels between devices.

## 1. The OSI Model

The OSI model divides network communication into seven layers.

| Layer | Name | Function |
|---|---|---|
| 7 | Application | Provides networking services to applications |
| 6 | Presentation | Handles data formatting and representation |
| 5 | Session | Manages communication sessions |
| 4 | Transport | Supports end-to-end data delivery |
| 3 | Network | Handles logical addressing and routing |
| 2 | Data Link | Handles local delivery of frames |
| 1 | Physical | Transmits raw bits through network media |

## 2. The TCP/IP Model

The TCP/IP model is a practical framework used in real-world networking.

It has four layers: Application, Transport, Internet and Network Interface.

I learned how these layers relate to the OSI model and support communication between different systems.

## 3. Encapsulation and De-encapsulation

Encapsulation is the process of adding protocol information to data as it moves through networking layers before transmission.

De-encapsulation is the reverse process, where the receiving system processes and removes that information as data moves up the layers.

## 4. TCP Three-Way Handshake

The room introduced how TCP establishes a connection between devices using three steps:

1. **SYN:** The client requests a connection.
2. **SYN-ACK:** The server acknowledges the request and responds.
3. **ACK:** The client acknowledges the server's response.

This process establishes a TCP connection before application data is exchanged.

## 5. Basic Networking Tools

The room also introduced command-line tools used to investigate network connections.

| Tool | Purpose |
|---|---|
| `ping` | Tests connectivity and measures response times |
| `traceroute` | Examines the path packets take to a destination |
| `whois` | Retrieves domain registration information |
| `dig` | Queries DNS records |

These tools help with basic network troubleshooting and investigation.

## Connection to Cybersecurity

Understanding networking concepts helps cybersecurity professionals investigate suspicious network activity, identify communication problems and understand how systems exchange information.

Learning about protocols, network layers and troubleshooting tools provides a foundation for more advanced security topics.

## Personal Reflection

This activity helped reinforce the networking concepts introduced during our TS Academy class.

I found the TCP three-way handshake and encapsulation process particularly interesting because they explain some of the steps involved when computers exchange information.

I am gradually becoming more familiar with networking terminology and how these concepts relate to cybersecurity.

## Next Steps

- Revise the OSI and TCP/IP models.
- Practise basic networking commands.
- Develop a better understanding of IP addressing and network protocols.
- Continue exploring network security fundamentals.

## Learning Resource

[TryHackMe — Introductory Networking](https://tryhackme.com/room/introtonetworking)

---

**Day 21/30 — Networking Learning Documentation**
