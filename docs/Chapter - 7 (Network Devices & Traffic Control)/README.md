# Chapter 7: Network Devices & Traffic Control

Welcome to Chapter 7 of the Networking Mastery Lab. This chapter covers **Firewalls, Load Balancers, Proxies, and VPNs** — the essential traffic control devices, security appliances, and load-distribution architectures used in cloud and enterprise networks.

---

## Covered Topics

- [**Firewalls & Network Access Rules**](docs/firewalls.md)
  - Core problem firewalls solve (Security checkpoint inspecting packets)
  - Source IP, Destination IP, Port, and Protocol criteria
  - Inbound vs. Outbound security rules
  - Stateful vs. Stateless Firewalls: **AWS Security Groups** (Stateful) vs. **AWS Network ACLs / NACLs** (Stateless)

- [**Load Balancers**](docs/load-balancers.md)
  - Single Point of Failure (SPOF) prevention & high availability
  - Traffic distribution algorithms (Round Robin, Least Connections, IP Hash)
  - Periodic Health Checks & automatic failover rerouting
  - AWS Load Balancers: Application Load Balancer (**ALB** - Layer 7), Network Load Balancer (**NLB** - Layer 4), Classic (**CLB**), and Gateway (**GLB**)

- [**Forward Proxy vs. Reverse Proxy**](docs/proxy-vs-reverse-proxy.md)
  - Golden Memory Rule: Forward proxy protects the *Client*; Reverse proxy protects the *Server*
  - Forward Proxy: Anonymity, corporate content filtering, client IP masking
  - Reverse Proxy: Load balancing, SSL/TLS termination, CDN caching, backend masking
  - Real-world example: **Cloudflare CDN** acting as a server-side reverse proxy

- [**VPN Basics (Virtual Private Networks)**](docs/vpn-basics.md)
  - Encrypted tunneling mechanics over public/untrusted networks
  - Use cases: Security on public Wi-Fi, corporate VPC remote access, privacy, bypassing geo-blocks
  - Crucial distinction: **VPN** (Security/Encryption by choice) vs. **NAT** (IP addressing necessity without encryption)
