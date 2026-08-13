# CIDR (Classless Inter-Domain Routing) Guide

## What is CIDR?

**CIDR (Classless Inter-Domain Routing)** is a method used to allocate IP addresses and route IP packets flexibly without relying on traditional legacy IP address classes (Class A, B, C).

Introduced in 1993 (RFC 1518 and RFC 1519), CIDR allowed for more efficient allocation of IPv4 addresses and prevented rapid IP address exhaustion.

---

## CIDR Notation Format

CIDR notation appends a prefix length (slash notation) to an IP address:

$$\text{IP Address / Prefix Length}$$

### Example: `192.168.1.0/24`
* **Base IP**: `192.168.1.0`
* **Prefix Length (`/24`)**: Indicates that the first 24 bits represent the **Network Portion**, and the remaining 8 bits ($32 - 24$) represent the **Host Portion**.

---

## How to Calculate Total & Usable IPs

Given a CIDR block with prefix length $N$:

1. **Total Number of IP Addresses**:
   $$\text{Total IPs} = 2^{(32 - N)}$$

2. **Usable Number of Standard IP Addresses**:
   $$\text{Usable IPs} = 2^{(32 - N)} - 2$$
   *(Subtracting 1 Network Address and 1 Broadcast Address)*

---

## Common CIDR Prefix Cheat Sheet

| CIDR Prefix | Subnet Mask | Host Bits ($32 - N$) | Total IPs | Standard Usable IPs | Common Cloud Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **/32** | `255.255.255.255` | 0 | 1 | 1 | Single Host / Specific Firewall Rule |
| **/30** | `255.255.255.252` | 2 | 4 | 2 | Point-to-Point Links |
| **/28** | `255.255.255.240` | 4 | 16 | 14 (11 in AWS) | Very Small Microservice Subnet |
| **/24** | `255.255.255.0` | 8 | 256 | 254 (251 in AWS) | Standard K8s / VPC Subnet Size |
| **/20** | `255.255.240.0` | 12 | 4,096 | 4,094 (4,091 in AWS) | Large Enterprise Subnet |
| **/16** | `255.255.0.0` | 16 | 65,536 | 65,534 (65,531 in AWS)| Standard AWS VPC Allocation |
| **/8** | `255.0.0.0` | 24 | 16,777,216 | 16,777,214 | Class A Enterprise Network Range |

---

## CIDR Block Calculation Examples

### Example 1: `10.0.0.0/16`
* Prefix = 16 bits
* Host bits = $32 - 16 = 16$
* Total IPs = $2^{16} = 65,536$
* Range: `10.0.0.0` to `10.0.255.255`

### Example 2: `10.0.1.0/24`
* Prefix = 24 bits
* Host bits = $32 - 24 = 8$
* Total IPs = $2^8 = 256$
* Range: `10.0.1.0` to `10.0.1.255`

---

## DevOps & Cloud Best Practices

1. **Avoid Overlapping CIDR Blocks**: When peering VPCs or connecting on-premises networks via VPN / DirectConnect, ensure CIDR blocks do not overlap.
2. **Plan for Future Scale**: Use `/16` for main VPCs so you have plenty of room to subdivide into multiple `/24` subnets across multiple Availability Zones.
3. **Least Privilege Ingress**: In Security Groups and Network ACLs, avoid opening `/0` (`0.0.0.0/0`) to the internet except for public HTTP/HTTPS traffic.
