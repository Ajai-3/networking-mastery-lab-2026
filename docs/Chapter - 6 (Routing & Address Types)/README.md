# Chapter 6: Routing & Address Types

Welcome to Chapter 6 of the Networking Mastery Lab. This chapter covers **IP Routing, Address Types, NAT, MAC Addressing, and IPv4/IPv6 Protocols** — the core mechanisms governing how packets navigate across physical hardware and logical networks in modern cloud and hybrid environments.

---

## Covered Topics

- [**Routing Basics**](docs/routing-basics.md)
  - Core definition of Layer 3 packet routing
  - Hop-by-hop forwarding model (Each router only knows the next hop)
  - Route tables and default routes (`0.0.0.0/0`)
  - Real-world cloud application: AWS VPC Public/Private Subnet Route Tables

- [**Public vs. Private IP Addresses**](docs/public-private-ip.md)
  - Distinctions between globally routable Public IPs and local Private IPs
  - Reserved RFC 1918 Private IP Ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`)
  - Why Private IPs exist: Address exhaustion prevention & default security
  - Real-world cloud application: AWS VPC CIDR blocks (e.g., `10.0.0.0/16`)

- [**Network Address Translation (NAT)**](docs/nat.md)
  - How NAT translates private IP packets into public IP traffic
  - Step-by-step address rewriting lifecycle (Outbound source translation & Inbound destination translation)
  - Home Wi-Fi router NAT analogy
  - Real-world cloud application: AWS NAT Gateway in private subnets

- [**MAC Address & Layer 2 Addressing**](docs/mac-address.md)
  - Hardware-level NIC identifiers vs. logical Layer 3 IP addresses
  - MAC address 48-bit structure (3-byte OUI vendor code + 3-byte NIC identifier)
  - ARP (Address Resolution Protocol): Mapping IP addresses to physical MAC addresses

- [**IPv4 vs. IPv6**](docs/ipv4-vs-ipv6.md)
  - IPv4 32-bit architecture (~4.3 Billion addresses) and global address exhaustion
  - IPv6 128-bit architecture (~3.4 × $10^{38}$ addresses) and quad-A (`AAAA`) DNS records
  - Dual-Stack Architecture: Running IPv4 and IPv6 concurrently during global transition
