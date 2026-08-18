# Routing Basics

## Covered Topics

- [What is Routing?](#what-is-routing)
- [The Ball-Passing Analogy (Intuitive Understanding)](#the-ball-passing-analogy-intuitive-understanding)
- [How Routing Decisions Work (Hop-by-Hop)](#how-routing-decisions-work-hop-by-hop)
- [Route Tables — The Local Decision Engine](#route-tables--the-local-decision-engine)
- [What 0.0.0.0/0 Means & Direct Local Traffic](#what-00000-means--direct-local-traffic)
- [Static vs. Default Routes & Longest Prefix Match](#static-vs-default-routes--longest-prefix-match)
- [What Happens When a Route Lookup Fails? (The 3-Outcome Rule)](#what-happens-when-a-route-lookup-fails-the-3-outcome-rule)
- [How Routers Learn Routes (Brief Awareness)](#how-routers-learn-routes-brief-awareness)
- [Packet TTL vs. DNS TTL (Crucial Distinction)](#packet-ttl-vs-dns-ttl-crucial-distinction)
- [Real-World Cloud Connection (AWS VPC Route Tables)](#real-world-cloud-connection-aws-vpc-route-tables)

---

## What is Routing?

**Routing** is the Layer 3 (Network Layer) process of moving data packets from a source host to a destination host across interconnected networks. 

Instead of a single direct physical wire, network traffic travels through a chain of intermediate devices called **routers**, with each router making forwarding decisions at every point along the journey.

---

## The Ball-Passing Analogy (Intuitive Understanding)

Imagine you want to send a ball to a friend who lives very far away — too far to throw it directly:

Instead of throwing it all the way yourself, you hand it to your neighbor, who hands it to their neighbor, and so on, until it eventually reaches your friend far away.

**The Key Insight:** None of these people know the full path to your friend. Each person only knows one thing: *"If the ball needs to go toward that direction, I hand it to this specific neighbor next."* That is their personal rule book. 
In networking, **that rule book is the Route Table**, and **each person is a Router**.

### Concept Mapping:
- **You** $\rightarrow$ Source Host (Sender).
- **Your Friend (Far Away)** $\rightarrow$ Destination Host (Receiver).
- **Each Neighbor in the Chain** $\rightarrow$ A Router.
- **Neighbor's Personal Rule Book** $\rightarrow$ Route Table.
- **"Hand it to this neighbor for that direction"** $\rightarrow$ Route Table Entry (Destination CIDR $\rightarrow$ Next Hop).
- **Nobody knows the full path, only the next hand-off** $\rightarrow$ Hop-by-Hop Forwarding.

### 3 Things That Can Happen Along the Way:
1. **Specific Rule Exists:** The neighbor has a rule for that direction $\rightarrow$ Passes the ball on normally (*Specific Route Match*).
2. **Fallback Rule Exists:** The neighbor has no specific rule, but has a *"when in doubt, give it to this one guy"* fallback $\rightarrow$ Passes it to the fallback (*Default Route `0.0.0.0/0`*).
3. **No Rule & No Fallback:** The neighbor has no rule and no fallback $\rightarrow$ Doesn't guess, doesn't hold it, stops and sends word back to you that the ball couldn't be delivered (*Packet Dropped + ICMP "Destination Unreachable"*).

---

## How Routing Decisions Work (Hop-by-Hop)

![Routing Decisions Diagram](../image/routing-decisions.png)

A fundamental principle of network routing is that **each router along the path only knows the next hop**, not the entire end-to-end path.

> **Analogy to DNS:**
> This operates similarly to how the DNS resolution hierarchy works — each server in the chain (Root $\rightarrow$ TLD $\rightarrow$ Authoritative) only knows which server to point you to next. No single router needs to store a master map of the entire global internet.

---

## Route Tables — The Local Decision Engine

Every router, computer, and cloud VPC maintains an internal lookup table called a **Route Table**.

### How Every Router Processes an Arriving Packet (4-Step Flow):
1. **Read Destination IP:** Router reads the packet's target IP address.
2. **Check Matching Rules:** Compares IP against all CIDR entries in its Route Table.
3. **Pick Best Match:** Selects the most specific route (Longest Prefix Match) — no guessing, always a clear winner.
4. **Forward to Next Hop:** Sends packet out to the designated target interface.

| Destination CIDR | Target / Next Hop | Description |
| :--- | :--- | :--- |
| `10.0.0.0/16` | `local` | Internal VPC / LAN traffic (Direct Local Delivery) |
| `172.31.0.0/16` | `pcx-01234567` | VPC Peering connection (Specific Route) |
| `0.0.0.0/0` | `igw-01234567` | Default Gateway (Catch-all Internet Traffic) |

---

## What 0.0.0.0/0 Means & Direct Local Traffic

- **What `0.0.0.0/0` Means:** Default catch-all rule matching *every possible IP address* (*0 bits match requirement*).
- **When it is Picked:** Only as a last resort when no specific CIDR rule matches. Never picked over a specific rule.
- **Triggered Action:** Forwards packet to the default gateway (AWS Internet Gateway `igw-xxxx` or home ISP router).
- **Direct Local Delivery (No Hops Needed):**
  - If target IP is on the same local network (e.g. `10.0.0.0/16` `local`), router hands packet straight to the device.
  - **No external hops, no `0.0.0.0/0` fallback involved.** (Example: laptop sending a file to phone on home Wi-Fi).

---

## Static vs. Default Routes & Longest Prefix Match

- **Static Routes:** Manually configured routes pointing to specific target CIDRs (e.g., `172.31.0.0/16` for VPC Peering/VPN).
- **Default Route (`0.0.0.0/0`):** Catch-all fallback route.
- **Longest Prefix Match Rule:** Most specific CIDR mask length always wins over `0.0.0.0/0`.
  - *Example:* Traffic to `10.0.1.5` matches `10.0.1.0/24` (24 bits) over `10.0.0.0/16` (16 bits) and over `0.0.0.0/0` (0 bits).

---

## What Happens When a Route Lookup Fails? (The 3-Outcome Rule)

When a router checks an incoming packet's destination IP against its route table, there are **3 possible outcomes**:

1. **Specific Match Found:** Forwards packet to that next hop (Normal Case).
2. **Default Route Fallback (`0.0.0.0/0`):** Forwards to default gateway (*"if nothing else matches, send it here"*).
3. **No Match & No Default Route:** Router **drops (discards) the packet**. Router never guesses or forwards randomly.

### What Happens After a Packet is Dropped? (ICMP Feedback)
- Router sends an **ICMP "Destination Host Unreachable"** message back to the sender.
- Displays as *"Destination host unreachable"* or timeout in `ping` / `traceroute`.

---

## How Routers Learn Routes (Brief Awareness)

- **Static Routes:** Manually configured by administrators (e.g., AWS VPC route tables).
- **Dynamic Routing Protocols:** Routers automatically share route info with neighbors via protocols like **BGP (Border Gateway Protocol)** across the global internet.

---

## Packet TTL vs. DNS TTL (What is Hop Limit?)

Do not confuse **IP Packet TTL / Hop Limit** with **DNS TTL**:

- **DNS TTL:** Cache timer specifying how long a DNS answer is saved in seconds.
- **Packet TTL (IPv4) / Hop Limit (IPv6):** Field specifying the **maximum number of router hops allowed** before a packet is destroyed.

### What is a Hop?
- Passing through **1 router = 1 hop**.

### What Happens When Hop Limit Hits 0?
1. Every router forwarding a packet **decrements Hop Limit by 1**.
2. If Hop Limit reaches **0**:
   - Router **drops the packet immediately**.
   - Router sends an **ICMP `Time Exceeded` (Type 11)** error back to the sender.
3. **Purpose:** Prevents packets from looping infinitely forever in misconfigured network loops.

> **Hook to Troubleshooting Tools:**
> This is exactly how `traceroute` works in [traceroute.md](../../Chapter%20-%208%20%28Tools%20%26%20Troubleshooting%29/docs/traceroute.md) — it sends packets with `Hop Limit = 1, 2, 3...` to deliberately force each router along the path to hit 0, expire, and reveal its IP address!

---

## Real-World Cloud Connection (AWS VPC Route Tables)

If you have set up an AWS VPC (e.g., using Terraform):
- A **Public Subnet** has a route table entry pointing `0.0.0.0/0` to an **Internet Gateway (IGW)**.
- A **Private Subnet** has a route table entry pointing `0.0.0.0/0` to a **NAT Gateway** (or no internet route at all).

A route table is literally the set of rule cards governing where packets flow.