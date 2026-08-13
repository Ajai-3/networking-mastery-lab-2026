# Chapter 1: Networking Fundamentals (IP Address, CIDR, Subnets, Ports)

Welcome to Chapter 1 of the Networking Mastery Lab. This chapter covers foundational networking concepts essential for system administration, DevOps, cloud engineering, and network architecture.

---

## Covered Topics

- [**IP Address**](docs/ip-address.md)
  - IPv4 vs. IPv6 architecture and comparison
  - Public vs. Private IP addressing
  - Dotted-decimal to binary conversion mechanics
  - Digital storage units reference (Bits, Bytes, KB, MB, GB, TB, PB, EB)

- [**CIDR (Classless Inter-Domain Routing)**](docs/cidr.md)
  - CIDR block structure (Base IP & Prefix length)
  - Understanding prefix masks and IP address pools
  - Subnet vs. host IP designation rules
  - Formula for calculating available IP addresses ($2^{(32 - \text{Prefix})}$)

- [**Subnets**](docs/subnets.md)
  - Public vs. Private subnet architecture
  - Subnetting design strategies: FLSM (Fixed Length) vs. VLSM (Variable Length)
  - Key components: Route Tables, Internet Gateways (IGW), and NAT Gateways
  - Trade-offs, advantages, and disadvantages of subnetting

- [**Ports**](docs/ports.md)
  - Layer 4 (Transport Layer) port mechanics & socket pairs
  - Port classification: Well-Known (0–1023), Registered (1024–49151), Ephemeral (49152–65535)
  - Essential DevOps port reference guide (SSH, HTTP/S, DNS, Databases, Monitoring)
  - Connection-oriented TCP vs. connectionless UDP protocols
