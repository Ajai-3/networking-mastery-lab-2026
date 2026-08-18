#  <img src="https://cdn.simpleicons.org/wireshark/167FE5" width="40" height="40" /> NETWORKING - Complete Documentation
This documentation covers everything you need to know about Computer Networking. It provides a comprehensive guide to fundamental networking concepts, including the 7 layers of the OSI Model (Physical, Data Link, Network, Transport, Session, Presentation, and Application), protocols, packet routing, and DevOps networking practices. After reading this, you will fully understand how data travels across modern networks and how to inspect, manage, and troubleshoot networking infrastructure reliably.

---

## About This Repository

The **Networking Mastery Lab 2026** is an end-to-end, production-grade learning guide designed specifically for **DevOps Engineers, Cloud Architects, and Systems Administrators**. It bridges theoretical computer networking with real-world cloud infrastructure (AWS, Cloudflare, Vercel) and practical command-line troubleshooting.

Each chapter features beginner-friendly analogies, technical deep-dives, visual diagrams, and real-world failure scenarios to make complex networking concepts intuitive and memorable.

---

## Table of Contents & Chapter Breakdown

### 📌 [Chapter 1: IP Address, CIDR, Subnets, Ports](docs/Chapter%20-%201%20%28IP%20Address%2C%20CIDR%2C%20Subnets%2C%20Ports%29/README.md)
- IPv4 address anatomy, octets, and binary representation
- Classless Inter-Domain Routing (CIDR) notation and subnet masks
- Subnetting mechanics, usable IP calculations, and host boundaries
- Well-known ports (22, 80, 443, 3306, 5432) and Layer 4 socket concepts

### 📌 [Chapter 2: OSI Model](docs/Chapter%20-%202%20%28OSI%20Model%29/README.md)
- Complete 7-Layer OSI Model breakdown (Physical $\rightarrow$ Application)
- Data Encapsulation and Decapsulation flow (Bits $\rightarrow$ Frames $\rightarrow$ Packets $\rightarrow$ Segments $\rightarrow$ Data)
- Real-world protocol mapping and DevOps interview cheat sheets

### 📌 [Chapter 3: TCP/UDP](docs/Chapter%20-%203%20%28TCP/UDP%29/README.md)
- TCP 3-way handshake (`SYN` $\rightarrow$ `SYN-ACK` $\rightarrow$ `ACK`) and 4-way termination
- Connection-oriented TCP vs. Connectionless UDP performance tradeoffs
- TCP flow control, sliding window mechanics, and sequence/ack numbers

### 📌 [Chapter 4: DNS (Domain Name System)](docs/Chapter%20-%204%20%28DNS%29/README.md)
- DNS resolution flow: Recursive Resolvers, Root Servers, TLD Servers, and Authoritative Servers
- ISP default resolvers and public DNS providers (`1.1.1.1` vs `8.8.8.8`)
- The 13 root server IP identities ($A$–$M$), 512-byte UDP packet limit, and Anycast routing
- Core DNS record types (A, AAAA, CNAME, MX, TXT, NS, PTR)

### 📌 [Chapter 5: HTTP / HTTPS](docs/Chapter%20-%205%20%28HTTP/HTTPS%29/README.md)
- Request-Response lifecycle, HTTP verbs (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), Idempotency vs. Safety
- Comprehensive HTTP Status Codes breakdown (1xx–5xx), including `415 Unsupported Media Type`
- HTTPS security, TLS/SSL hybrid encryption, Handshake sequence, and Port 80 vs. 443
- Headers, Cookies (`HttpOnly`, `Secure`, `SameSite`), Session security, and CORS headers (`HSTS`, `CSP`)

### 📌 [Chapter 6: Routing & Address Types](docs/Chapter%20-%206%20%28Routing%20&%20Address%20Types%29/README.md)
- Hop-by-hop routing mechanics, Route Tables, and the Ball-Passing Analogy
- Static vs. Default routes (`0.0.0.0/0`) and the **Longest Prefix Match** rule
- Public vs. Private IPs (RFC 1918 ranges) and IPv4 exhaustion
- Network Address Translation (NAT), one-way connection rule, and AWS NAT Gateways
- MAC addresses vs. IP addresses, ARP resolution, and IPv4 vs. IPv6 dual-stack architecture

### 📌 [Chapter 7: Network Devices & Traffic Control](docs/Chapter%20-%207%20%28Network%20Devices%20&%20Traffic%20Control%29/README.md)
- Firewalls: Stateful (**AWS Security Groups**) vs. Stateless (**AWS NACLs**)
- Load Balancers: Traffic algorithms (Round Robin, Least Connections, IP Hash), Health Checks, and AWS ALB/NLB/CLB/GLB
- Forward Proxy (Client protection) vs. Reverse Proxy (Server protection & Cloudflare CDN)
- Virtual Private Networks (VPNs) vs. NAT comparison

### 📌 [Chapter 8: Network Tools & Troubleshooting](docs/Chapter%20-%208%20%28Tools%20&%20Troubleshooting%29/README.md)
- Hands-on CLI diagnostic tools: `ping`, `traceroute`, `nslookup`, `dig`, `netstat`/`ss`, and `curl`
- The ICMP blocking gotcha on modern CDNs (Vercel) and why `curl` is the ultimate truth tool
- Tracing multi-hop CNAME alias chains (`ArtChain` $\rightarrow$ `Vercel`)
- 4-step systematic diagnostic playbook (DNS $\rightarrow$ L3 Reachability $\rightarrow$ L4 Firewall $\rightarrow$ L7 HTTP Response)

### 📌 [Chapter 9: Linux Essentials for DevOps & Networking](docs/Chapter%20-%209%20%28Linux%20Essentials%20for%20DevOps%20&%20Networking%29/README.md)
- Navigation & File Basics (`pwd`, `ls -la`, `cd`, `find`)
- Log viewing & Editing (`cat`, `less`, `head`, `tail -f`, `vim` survival guide, `grep`)
- Permissions & Ownership (`rwx`, `chmod`, `chown`, `sudo`)
- Process & System Monitoring (`ps aux`, `top`/`htop`, `kill -9`, `df -h`, `du -sh`, `free -h`)
- Package & Service Management (`apt`/`yum`, `systemctl`, `journalctl -u service -f`)
- Archives & Compression (`tar -xzvf`, `zip`)

---

## References & Referenced Documentation

This documentation was authored and compiled using authoritative specifications, RFC standards, and production cloud documentation:

1. **IETF RFC Specifications:**
   - [RFC 791](https://datatracker.ietf.org/doc/html/rfc791) — Internet Protocol (IPv4 Specification)
   - [RFC 793](https://datatracker.ietf.org/doc/html/rfc793) — Transmission Control Protocol (TCP)
   - [RFC 1034 & 1035](https://datatracker.ietf.org/doc/html/rfc1034) — Domain Names - Concepts & Facilities
   - [RFC 1918](https://datatracker.ietf.org/doc/html/rfc1918) — Address Allocation for Private Internets
   - [RFC 2616 & RFC 7540](https://datatracker.ietf.org/doc/html/rfc7540) — Hypertext Transfer Protocol (HTTP/1.1 & HTTP/2)
   - [RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446) — The Transport Layer Security (TLS) Protocol Version 1.3

2. **Cloud & Web Infrastructure Documentation:**
   - [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/) — Security Groups, NACLs, Route Tables, Internet Gateways, NAT Gateways, and Elastic Load Balancing (ALB/NLB)
   - [Cloudflare Learning Center](https://www.cloudflare.com/learning/) — DNS Hierarchy, Anycast Routing, Reverse Proxies, and CDN Architecture
   - [Vercel Networking & Custom Domain Guides](https://vercel.com/docs/concepts/projects/domains) — CNAME Alias Records and Anycast Edge routing

3. **Web Standards & Developer Resources:**
   - [MDN Web Docs](https://developer.mozilla.org/) — HTTP Status Codes, Verbs, Headers, Cookies (`HttpOnly`/`Secure`), and CORS Policy
   - [Linux Manual Pages](https://man7.org/linux/man-pages/) — Systemd (`systemctl`, `journalctl`), Socket Statistics (`ss`), `dig`, `traceroute`, `grep`
