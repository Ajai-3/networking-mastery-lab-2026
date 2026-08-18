# traceroute — Network Path & Hop Diagnostic Tool

## Covered Topics

- [Quick-Start (The 3 Ws & ICMP Gotchas)](#quick-start-the-3-ws--icmp-gotchas)
- [What Problem traceroute Solves](#what-problem-traceroute-solves)
- [How traceroute Works (The Hop Limit / TTL Trick)](#how-traceroute-works-the-hop-limit--ttl-trick)
- [Command Syntax & Example Output](#command-syntax--example-output)
- [Key Insights & Troubleshooting Use Cases](#key-insights--troubleshooting-use-cases)

---

## Quick-Start (The 3 Ws & ICMP Gotchas)

- **What it does:** Shows the hop-by-hop path packets take across intermediate routers to a destination.
- **Why we use it:** To find out **where along the network path** a connection breaks (your local ISP, a middle backbone network, or near the destination host).
- **Same ICMP Limitation as Ping:** Modern CDNs and firewalls block ICMP probes. A full `* * *` output does **not** necessarily mean unreachable (as confirmed with `ArtChain` on Vercel!).
- **When to use it:** When a site is **genuinely unreachable** (confirmed by `curl` failing too) and you need to figure out where along the path it is failing!

---

## What Problem traceroute Solves

While `ping` tells you *if* a destination host is reachable, `traceroute` (or `tracert` on Windows) shows you **the exact step-by-step path (list of intermediate routers)** your packets take across the internet to reach that destination.

If a network connection fails or suffers from high latency, `traceroute` pinpoints **which specific router hop is dropping packets or causing a bottleneck**.

---

## How traceroute Works (The Hop Limit / TTL Trick)

![traceroute Hop Limit Diagram](../image/traceroute.png)

`traceroute` uses the **IP Packet TTL / Hop Limit** mechanism learned in [routing-basics.md](../../Chapter%20-%206%20%28Routing%20%26%20Address%20Types%29/docs/routing-basics.md):

### The Step-by-Step Trick:
1. Sends 1st probe packet with **`TTL = 1`**. The very first router decrements TTL to 0, drops the packet, and returns an **ICMP `Time Exceeded`** message. `traceroute` logs Hop 1's IP address and latency.
2. Sends 2nd probe packet with **`TTL = 2`**. Packet passes Hop 1, hits Hop 2 (where TTL becomes 0), drops, and returns Hop 2's IP.
3. Repeats this process (`TTL = 3, 4, 5...`), incrementing TTL by 1 each time, revealing each router along the path until the packet reaches the target host.

---

## Command Syntax & Example Output

### Linux / Mac Syntax:
```bash
traceroute example.com
```

### Windows Syntax:
```cmd
tracert example.com
```

### Sample Output:
```text
traceroute to example.com (93.184.216.34), 30 hops max, 60 byte packets
 1  192.168.1.1 (192.168.1.1)  2.103 ms  1.844 ms  1.921 ms   [Home Router Gateway]
 2  10.240.0.1 (10.240.0.1)  12.451 ms  11.892 ms  12.104 ms  [ISP Local Edge Node]
 3  172.16.100.5 (172.16.100.5)  25.140 ms  24.890 ms  25.012 ms [ISP Backbone Router]
 4  * * *                                                  [Router Blocking ICMP]
 5  93.184.216.34 (93.184.216.34) 45.120 ms 44.890 ms 45.001 ms [Destination Reached]
```

---

## Key Insights & Troubleshooting Use Cases

1. **Identifying Packet Dropping Hops:** If output shows `* * *` for a specific hop, that intermediate router is either blocking ICMP probes or dropping packets.
2. **Identifying High Latency Bottlenecks:** If latency jumps suddenly from `25ms` at Hop 3 to `250ms` at Hop 4, the link between Hop 3 and Hop 4 is congested (e.g., an under-sea fiber bottleneck or BGP routing delay).
3. **Difference from Ping:** `ping` gives end-to-end latency; `traceroute` gives per-hop latency.
