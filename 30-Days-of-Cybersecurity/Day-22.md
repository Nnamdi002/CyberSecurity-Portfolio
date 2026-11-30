# Day 22/30 — TryHackMe: DNS in Detail

**Date:** 30 November 2026  
**Academy:** TS Academy  
**Learning Platform:** TryHackMe  
**Room:** DNS in Detail  
**Module:** Networking and Threat Fundamentals

## Overview

Today, I explored the *DNS in Detail* room on TryHackMe to better understand how domain names are translated into IP addresses and how DNS supports communication across the internet.

This activity built on the networking concepts introduced during my TS Academy classes.

## 1. Understanding DNS

DNS stands for **Domain Name System**.

It translates human-readable domain names, such as `tryhackme.com`, into IP addresses that computers can use to locate and communicate with services.

DNS makes internet navigation easier because users do not need to memorise numerical IP addresses.

## 2. Domain Name Hierarchy

The room introduced the structure of domain names.

Using `www.example.com` as an example:

- **Top-Level Domain (TLD):** `.com`
- **Second-Level Domain:** `example`
- **Subdomain:** `www`

I also learned about generic top-level domains (gTLDs) and country-code top-level domains (ccTLDs).

## 3. Common DNS Record Types

| Record | Function |
|---|---|
| A | Maps a domain name to an IPv4 address |
| AAAA | Maps a domain name to an IPv6 address |
| CNAME | Points a domain name to another domain name |
| MX | Identifies mail servers responsible for receiving email |
| TXT | Stores text-based information, including domain verification and email authentication data |

Understanding these records is important because DNS supports more than website access. It also plays a role in email delivery and domain management.

## 4. How a DNS Request Works

I learned the basic steps involved in resolving a domain name.

1. The computer checks its local DNS cache.
2. If the address is not available, it contacts a recursive DNS resolver.
3. The resolver may contact a root DNS server.
4. The root server directs the request towards the appropriate TLD server.
5. The TLD server provides information about the authoritative DNS server.
6. The authoritative server supplies the requested DNS record.
7. The result is returned to the client and may be cached for future use.

## 5. DNS Caching

DNS caching temporarily stores lookup results so that repeated requests can be resolved more quickly.

The **Time to Live (TTL)** value determines how long a DNS response may remain cached.

Caching helps reduce unnecessary DNS queries and improve performance.

## 6. DNS and Cybersecurity

Understanding DNS is important in cybersecurity because attackers can abuse domain names and DNS services in different ways.

Examples include:

- DNS spoofing and cache poisoning
- Malicious domains used for phishing
- DNS-based redirection to fraudulent websites
- Suspicious DNS queries associated with malware activity

Learning how DNS works provides a foundation for recognising and investigating these threats.

## Personal Reflection

Before studying DNS, I mainly understood website addresses as something we enter into a browser.

This room helped me understand the processes involved in locating websites and the different roles played by DNS servers and records.

I found the DNS lookup process particularly interesting because it explains how a familiar domain name can lead a computer to the correct network address.

## Next Steps

- Review common DNS record types.
- Practise DNS lookups using `nslookup`.
- Explore how DNS is used in network troubleshooting.
- Continue learning about DNS-related security threats.

## Learning Resource

[TryHackMe — DNS in Detail](https://tryhackme.com/room/dnsindetail)

---

**Day 22/30 — DNS Learning Documentation**
