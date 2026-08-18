# NAT — Network Address Translation

## Covered Topics

- [What Problem NAT Solves](#what-problem-nat-solves)
- [How NAT Works (Address Translation Mechanics)](#how-nat-works-address-translation-mechanics)
- [Inbound vs. Outbound Traffic — The One-Way Rule](#inbound-vs-outbound-traffic--the-one-way-rule)
- [Home Router NAT Analogy](#home-router-nat-analogy)
- [Real-World Cloud Connection (AWS NAT Gateway)](#real-world-cloud-connection-aws-nat-gateway)
- [NAT Gateway Requires a Public Subnet](#nat-gateway-requires-a-public-subnet)

---

## What Problem NAT Solves

As learned in [public-private-ip.md](./public-private-ip.md), devices on private networks are assigned private IP addresses (e.g., `192.168.1.15` or `10.0.1.45`) that are **not routable on the public internet**.

**NAT (Network Address Translation)** is the networking mechanism that allows devices with private IP addresses to access the public internet using a shared Public IP address.

---

## How NAT Works (Address Translation Mechanics)

![How NAT Works Diagram](../image/how-nat-works.png)

When a private device sends an outbound request to an external server on the internet:

### The Translation Steps:
1. **Outbound Packet:** The laptop sends a packet with source `192.168.1.15`.
2. **Source Translation:** The NAT router intercepts the packet, changes the source IP to its own **Public IP** (`203.0.113.45`), records the translation in its NAT state table, and forwards the packet to the internet.
3. **Inbound Response:** The destination server replies to `203.0.113.45`.
4. **Destination Translation:** The NAT router receives the response, looks up its NAT state table, translates the destination IP back to `192.168.1.15`, and delivers the packet to the laptop.

---

## Inbound vs. Outbound Traffic — The One-Way Rule

![Inbound vs Outbound Traffic Diagram](../image/inbound-outbound.png)

Understanding connection initiation is critical for cloud security:

- **Outbound Traffic:** Traffic leaving your device/instance, going out to an external destination.
- **Inbound Traffic:** Traffic coming into your device/instance, initiated from somewhere else on the internet.

NAT (and AWS NAT Gateway specifically) only handles **outbound-initiated** traffic.

> **The One-Way Security Rule:**
> - A private instance **can initiate** an outbound request to the internet $\rightarrow$ NAT allows this.
> - The internet **cannot initiate** an unsolicited inbound connection into a private instance $\rightarrow$ NAT blocks this completely.

---

## Home Router NAT Analogy

Your home router receives **one single Public IP address** from your ISP. However, every device connected to your Wi-Fi (laptops, phones, smart TVs) gets a unique **Private IP** (`192.168.1.x`). 

NAT allows all 20 devices in your house to share that single Public IP simultaneously to load webpages, stream videos, and fetch data without running out of public IP addresses.

---

## Real-World Cloud Connection (AWS NAT Gateway)

This is **exactly the same concept as an AWS NAT Gateway** in cloud architecture:
- In an AWS VPC, EC2 instances placed inside a **Private Subnet** have no public IP addresses.
- To download OS security updates or software packages from the internet, private EC2 instances route outbound traffic through an **AWS NAT Gateway** placed in a Public Subnet.
- The NAT Gateway translates the private instance IP to its Elastic (Public) IP, fetches the updates, and returns them to the private instance.

---

## NAT Gateway Requires a Public Subnet

A NAT Gateway **cannot exist inside a private subnet alone** — it needs its own Public IP (Elastic IP) and a route table pointing to an **Internet Gateway (IGW)** to function, since it performs the public translation.

A production AWS VPC setup always requires **both**:
1. **Public Subnet:** Hosts the NAT Gateway, with a route table entry pointing `0.0.0.0/0` to an Internet Gateway (`igw-xxxx`).
2. **Private Subnet:** Hosts your actual application servers / database instances, with a route table entry pointing `0.0.0.0/0` to the NAT Gateway (`nat-xxxx`).

> **Common Misconception:**
> *"Private subnet means no internet access at all."* $\rightarrow$ **FALSE!** 
> A private subnet simply means instances are *not directly reachable from the internet*. Outbound internet access works perfectly via NAT, as long as a NAT Gateway exists in a public subnet within the VPC.