# DNS Lab with dnsmasq (Forwarder + Authoritative Simulation)

This project demonstrates how DNS resolution works in practice using a controlled lab environment built with `dnsmasq`. The goal is to visualize DNS query flow, caching behavior, and forwarder vs authoritative DNS roles using real packet analysis in Wireshark.

---

## Lab Objective

The purpose of this lab is to understand:

- How DNS queries travel between client, resolver, and authoritative servers
- The difference between recursive forwarding and authoritative DNS responses
- DNS caching behavior
- Real-time DNS traffic inspection using Wireshark

## Setup

- Server 1 → DNS forwarder/cache (dnsmasq) -> 192.168.202.173
  Role:
  - Acts as a recursive DNS resolver
  - Forwards lab.local queries to Server 2
  - Caches responses for faster lookup
- Server 2 → “authoritative-like” DNS (dnsmasq serving your fake domain) -> 192.168.202.174
  Role:
  - Hosts fake domain: lab.local
  - Provides DNS records (A, CNAME)
  - Simulates authoritative DNS behavior

- Kali → client -> 192.168.202.171

## Configurations

- Server 2 (Authoritative-like DNS)
  domain=soc.local
  local=/soc.local/

  address=/web.soc.local/192.168.202.174
  address=/app.soc.local/192.168.202.174

  cname=alias.lab.local,web.lab.local
  ![alt text](image-1.png)

- Server 1 (DNS Forwarder)
  server=/lab.local/192.168.202.174
  server=8.8.8.8
  cache-size=1000

  ![alt text](image-2.png)

## How DNS Queries Travel (Client -> Resolver -> Authoritative)

![alt text](image.png)

- What is shows?
- Client never talks directly to “authoritative DNS”
- Resolver is the middleman
- DNS resolution is a multi-hop system, not a single lookup

**_ Recursive Behavior _**

- When client asks: web.soc.local
  Server 1 does NOT answer immediately. Instead it:

Checks cache
If not found → forwards query
Waits for answer
Returns final result to client

This is called:
Recursive behavior (acting on behalf of client)

**_ Authoritative response (Source of truth) _**
Server 2 (Authoritative DNS) does something much simpler:
It does NOT ask other servers
It does NOT recurse
It ONLY answers for domains it owns (lab.local)

Authoritative response (source of truth)

## Testing DNS Resolution

- Basic Query
  dig web.soc.local
  ![alt text](image-3.png)

- Query via specific resolver
  dig @192.168.202.173 web.soc.local
  ![alt text](image-4.png)

- Direct authoritative query
  dig @192.168.202.174 web.soc.local
  ![alt text](image-5.png)

## Wireshark Analysis

- DNS workflow in packet capture level
  ![alt text](image-6.png)

- Flow graph
  ![alt text](image-7.png)

## Video Demonstration

[![Demonstration of DNS Resolution Pipeline Lab Recursive and Authoritative with dnsmasq](https://img.shields.io/badge/YouTube-DNS%20Lab%20Demo-red?logo=youtube)](https://www.youtube.com/watch?v=o7JGTrp827Y)
