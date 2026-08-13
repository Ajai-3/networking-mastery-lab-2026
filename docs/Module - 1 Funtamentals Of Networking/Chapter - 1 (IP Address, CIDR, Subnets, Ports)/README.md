# Chapter 1: Networking Fundamentals (IP Address, CIDR, Subnets, Ports)

Welcome to **Chapter 1** of **Module 1: Fundamentals of Networking**. This chapter establishes the core IP networking foundations required for DevOps engineering, system administration, and cloud architecture (AWS / Azure / GCP).

---

## Chapter Topics & Navigation

Click any topic below to access the detailed notes, diagrams, and formulas:

* ### 1. [IP Addresses](./docs/ip-address.md)
  Learn about IPv4 vs. IPv6, public vs. private IP ranges (RFC 1918), static vs. dynamic IP leasing, and cloud IP concepts (Elastic IPs, NAT Gateways).

* ### 2. [CIDR Notation](./docs/cidr.md)
  Master Classless Inter-Domain Routing (`/24`, `/16`, `/32`), subnet mask conversions, IP range calculations, and cloud VPC CIDR design best practices.

* ### 3. [Subnets](./docs/subnets.md)
  Understand network segmentation, broadcast domains, public vs. private subnets, routing tables, and the **5 AWS-reserved IP addresses** per subnet.

* ### 4. [Network Ports](./docs/ports.md)
  Explore Layer 4 TCP vs. UDP ports, well-known port numbers (22, 80, 443, 3306, 5432, 6379, 8080), ephemeral client ports, and Linux port troubleshooting tools (`ss`, `lsof`, `nc`).

---

## Chapter Learning Objectives

1. Calculate total and usable IP addresses for any CIDR block in seconds.
2. Design isolated VPC subnet topologies with public and private tiers across multiple Availability Zones.
3. Identify standard service ports and troubleshoot firewalls, Security Groups, and NACLs efficiently.
