# Public vs. Private IP Addresses

## Covered Topics

- [Public vs. Private IP Overview](#public-vs-private-ip-overview)
- [Public IP Addresses](#public-ip-addresses)
- [Private IP Addresses & Reserved RFC 1918 Ranges](#private-ip-addresses--reserved-rfc-1918-ranges)
- [Why Private IPs Exist (Address Exhaustion & Security)](#why-private-ips-exist-address-exhaustion--security)
- [Real-World Cloud Connection (AWS VPC CIDR Blocks)](#real-world-cloud-connection-aws-vpc-cidr-blocks)

---

## Public vs. Private IP Overview

Every device connected to a network requires an IP address to communicate, but **not all IP addresses are globally reachable from the public internet**.

```
  [ Internet ] (Globally Reachable)
       │
       │ Public IP: 203.0.113.45 (Assigned by ISP / Cloud Provider)
       ▼
 [ Home Router / AWS IGW ]
       │
       ├────── Private IP: 192.168.1.10 (Laptop)
       ├────── Private IP: 192.168.1.11 (Mobile Phone)
       └────── Private IP: 192.168.1.12 (Smart TV)
```

---

## Public IP Addresses

- **Definition:** A globally unique IP address assigned by an Internet Service Provider (ISP) or Cloud Provider (AWS, GCP, Azure).
- **Reachability:** Directly accessible from anywhere in the world across the public internet.
- **Usage:** Web servers, public API gateways, external router interfaces.

---

## Private IP Addresses & Reserved RFC 1918 Ranges

- **Definition:** An IP address that is only unique within a local internal network (home Wi-Fi, corporate office LAN, AWS VPC).
- **Reachability:** **Not directly reachable from the public internet**. Routers on the public internet are configured to drop traffic destined for private IP ranges.

### Reserved Private IP Ranges (RFC 1918):

| Class | Private IPv4 Range | Total Addresses | Common Usage |
| :--- | :--- | :--- | :--- |
| **Class A** | `10.0.0.0` – `10.255.255.255` (`10.0.0.0/8`) | 16.7 Million | Large enterprise networks & AWS VPCs |
| **Class B** | `172.16.0.0` – `172.31.255.255` (`172.16.0.0/12`) | 1.04 Million | Medium networks & Docker containers |
| **Class C** | `192.168.0.0` – `192.168.255.255` (`192.168.0.0/16`) | 65,536 | Home routers & small office Wi-Fi |

---

## Why Private IPs Exist (Address Exhaustion & Security)

Private IP addresses exist for two crucial reasons:

1. **IPv4 Address Exhaustion:** IPv4 only supports ~4.3 billion total addresses. With tens of billions of smartphones, laptops, IoT devices, and servers globally, there are not enough public IPv4 addresses for every device. Private IPs allow millions of devices to reuse the same local IP ranges.
2. **Security by Default:** Devices assigned only private IPs cannot be scanned or directly accessed by external attackers on the internet.

---

## Real-World Cloud Connection (AWS VPC CIDR Blocks)

When setting up an AWS VPC (e.g., using Terraform):
- The primary CIDR block you define (such as `10.0.0.0/16`) comes directly from the **RFC 1918 Private IP Range**.
- EC2 instances launched inside private subnets receive private IPs (like `10.0.1.45`), insulating them from direct public internet exposure.