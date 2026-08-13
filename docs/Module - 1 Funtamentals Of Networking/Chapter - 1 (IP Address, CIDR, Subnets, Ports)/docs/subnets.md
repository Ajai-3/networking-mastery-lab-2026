# Subnets Guide (Networking & DevOps)

## What is a Subnet?

A **Subnet (Subnetwork)** is a logical subdivision of an IP network. Dividing a large network into smaller subnetworks improves network performance, security, and management efficiency.

---

## Why Use Subnets?

1. **Security Isolation**: Group resources logically (e.g., isolate database servers in private subnets separate from web servers).
2. **Reduced Network Congestion**: Limit broadcast domain traffic to localized subnets.
3. **Improved Routing Efficiency**: Simplify route tables and traffic policies across regions and availability zones.

---

## Anatomy of a Subnet Range

For any standard IPv4 subnet range (e.g., `10.0.1.0/24`):

![Subnet Diagram](../image/subnets.png)

### Key Addresses in a Standard Subnet:
* **Network Address**: First IP in the range (`10.0.1.0`). Identifies the subnet itself.
* **Broadcast Address**: Last IP in the range (`10.0.1.255`). Used to send data to all hosts in the subnet.
* **Usable Host Addresses**: Everything in between (`10.0.1.1` – `10.0.1.254`).

---

## AWS Reserved IP Addresses (Cloud Specific Rule)

In traditional networking, **2 IP addresses** are reserved per subnet (Network & Broadcast).

However, cloud providers like **AWS reserve 5 IP addresses** in every subnet (e.g., for `10.0.1.0/24`):

| Reserved IP | Purpose / Function |
| :--- | :--- |
| `10.0.1.0` | **Network Address** |
| `10.0.1.1` | **VPC Router** / Default Gateway |
| `10.0.1.2` | **DNS Server** (AmazonProvidedDNS) |
| `10.0.1.3` | **Future Use** (Reserved by AWS) |
| `10.0.1.255` | **Network Broadcast Address** (AWS VPC does not support broadcast, but reserves it) |

> [!NOTE]
> For a `/24` subnet in AWS, you get $256 - 5 = 251$ usable IP addresses for your resources (EC2, RDS, ALB, etc.).

---

## Public Subnet vs. Private Subnet

| Feature | Public Subnet | Private Subnet |
| :--- | :--- | :--- |
| **Internet Gateway (IGW) Route** | Has a direct route to `0.0.0.0/0` via IGW | No direct route to IGW |
| **Public IP Auto-Assign** | Often enabled | Disabled |
| **Outbound Internet Access** | Direct via Internet Gateway | Indirect via **NAT Gateway** / NAT Instance |
| **Inbound Internet Access** | Allowed (if Security Group/NACL permits) | Blocked from public internet |
| **Typical Use Cases** | Bastion Hosts, ALB, Public Web Frontends | Database Instances, Application Backend, Microservices |

---

## Architecture Example: Multi-AZ Subnet Design

In enterprise cloud deployment, subnets are distributed across multiple Availability Zones (AZs) for High Availability (HA):

```
VPC CIDR: 10.0.0.0/16
├── Availability Zone A (us-east-1a)
│   ├── Public Subnet A:  10.0.1.0/24
│   └── Private Subnet A: 10.0.2.0/24
└── Availability Zone B (us-east-1b)
    ├── Public Subnet B:  10.0.3.0/24
    └── Private Subnet B: 10.0.4.0/24
```
