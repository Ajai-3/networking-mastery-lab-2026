# Firewalls & Network Access Rules

## Covered Topics

- [What Problem Firewalls Solve](#what-problem-firewalls-solve)
- [How Firewalls Filter Traffic (The Security Guard Analogy)](#how-firewalls-filter-traffic-the-security-guard-analogy)
- [Inbound vs. Outbound Firewall Rules](#inbound-vs-outbound-firewall-rules)
- [Stateful vs. Stateless Firewalls (AWS Security Groups vs. NACLs)](#stateful-vs-stateless-firewalls-aws-security-groups-vs-nacls)

---

## What Problem Firewalls Solve

Without traffic controls, any device connected to the internet can be scanned, probed, or targeted with malicious network packets. 

A **Firewall** is a security checkpoint system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

---

## How Firewalls Filter Traffic (The Security Guard Analogy)

![Firewall Filtering Diagram](../image/firewall.png)

Think of a firewall as a strict **building security guard** inspecting every arriving and departing data packet against a rulebook.

### 4 Criteria Inspected by Firewalls:
1. **Source IP Address:** Where the packet originated.
2. **Destination IP Address:** Where the packet is going.
3. **Destination Port Number:** Target service (e.g., Port 80 for HTTP, Port 443 for HTTPS, Port 22 for SSH).
4. **Transport Protocol:** Layer 4 protocol (TCP vs. UDP vs. ICMP).

---

## Inbound vs. Outbound Firewall Rules

- **Inbound Rules:** Control traffic initiated from external sources seeking to enter your network/instance.
  - *Example Rule:* "Allow inbound TCP Port 443 (HTTPS) from `0.0.0.0/0` (Anywhere); Block all other inbound ports."
- **Outbound Rules:** Control traffic initiated from inside your network seeking to reach external destinations.
  - *Example Rule:* "Allow outbound TCP Port 80/443 so servers can fetch software updates from the internet."

---

## Stateful vs. Stateless Firewalls (AWS Security Groups vs. NACLs)

The distinction between **Stateful** and **Stateless** filtering is a fundamental networking and cloud interview topic:

| Feature | Stateful Firewall (AWS Security Groups) | Stateless Firewall (AWS Network ACLs - NACLs) |
| :--- | :--- | :--- |
| **Attachment** | Attached directly to Instance (ENI level) | Attached at the Subnet boundary level |
| **Response Traffic** | **Automatically Allowed** (Remembers connection state) | **Must be explicitly allowed in BOTH directions** |
| **Rule Processing** | Evaluates ALL rules before making a decision | Evaluates rules in strict numerical order (1–32766) |
| **Default State** | Denies all inbound, allows all outbound | Allows all inbound and outbound (Default NACL) |

### Why This Matters in Production:
- **Stateful (Security Group):** If you allow inbound traffic on Port 443, the firewall *remembers the state of the connection* and automatically permits the response outbound traffic to return to the client.
- **Stateless (NACL):** Does not remember connection state. If you allow inbound traffic on Port 443, you **must also explicitly create an outbound rule** allowing response traffic on ephemeral ports (`1024–65535`), otherwise the response is dropped.