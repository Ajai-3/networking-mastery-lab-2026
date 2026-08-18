# DNS Resolution Process

## Covered Topics

- [Key DNS Server Roles](#key-dns-server-roles)
- [Step-by-Step Resolution Flow](#step-by-step-resolution-flow)
- [Recursive vs. Iterative Queries (Interview Favorite)](#recursive-vs-iterative-queries)
- [Caching and TTL (Time To Live)](#caching-and-ttl-time-to-live)
- [The DNS Hierarchy Funnel](#the-dns-hierarchy-funnel)
- [Public DNS Resolvers (8.8.8.8 & 1.1.1.1)](#public-dns-resolvers-8888--1111)
- [DNS Deep Dive & Frequently Asked Questions (Q&A)](#dns-deep-dive--frequently-asked-questions-qa)

---

## What is an ISP (Internet Service Provider)?

**ISP** stands for **Internet Service Provider**. It is the telecommunications company that provides your home, office, or mobile device with a physical or wireless gateway connection to the global internet (e.g., Comcast/Xfinity, AT&T, Verizon, Jio, Airtel, Vodafone).

### Key Responsibilities of an ISP:
1. **Internet Connectivity:** Connects your router or mobile phone to the global optical fiber and satellite backbone.
2. **Public IP Allocation:** Assigns your home router a Public IP address so destination servers on the internet know where to send return packets.
3. **Default DNS Resolver Service:** When you connect to your ISP, it automatically configures your router to use the **ISP's Default DNS Resolver**. Every DNS request you make goes to your ISP's servers first unless you manually configure a public DNS resolver (such as Cloudflare `1.1.1.1` or Google `8.8.8.8`).

---

## Key DNS Server Roles

When you type `example.com` into your browser, several specialized servers work together to resolve the name to an IP address:

1. **DNS Resolver (Recursive Resolver):** Usually your ISP's server or a public resolver (e.g., `8.8.8.8`, `1.1.1.1`). This is the component that performs all the multi-hop legwork on your behalf.
2. **Root DNS Server:** The top of the DNS hierarchy. It doesn't hold the final IP address, but it knows which Top-Level Domain (TLD) server to direct you to next.
3. **TLD DNS Server (Top-Level Domain):** Handles top-level extensions (`.com`, `.org`, `.net`, `.in`, etc.). Knows which authoritative server manages a specific domain inside that TLD.
4. **Authoritative DNS Server:** The server that holds the official, final DNS records for the target domain (e.g., `example.com`).

---

## Step-by-Step Resolution Flow

![DNS Resolution Flow Diagram](../image/dns-resolution-flow.png)

Here is what happens when you type `example.com` into your browser:

1. **Browser Request:** You type `example.com`.
2. **Local Cache Check:** Your device checks its local browser cache and OS cache (*"Have I looked this up recently?"*). If cached, resolution finishes immediately.
3. **Resolver Query:** If not cached locally, the request goes to your configured DNS Resolver.
4. **Resolver Cache Check:** The resolver checks its own cache. If missing, it initiates the multi-hop lookup:
   - **Queries Root Server:** *"Who handles `.com` domains?"* $\rightarrow$ Root replies: *"Ask this `.com` TLD server."*
   - **Queries TLD Server:** *"Who handles `example.com`?"* $\rightarrow$ TLD replies: *"Ask this Authoritative server."*
   - **Queries Authoritative Server:** *"What is the IP for `example.com`?"* $\rightarrow$ Authoritative server returns the `A Record` with the exact IP address.
5. **Response to Client:** The resolver caches the result and returns the IP address to your browser.
6. **HTTP/TCP Connection:** Your browser connects directly to that IP address via TCP/HTTP — DNS's job is complete.

---

## Recursive vs. Iterative Queries

This distinction is a fundamental networking interview question:

- **Recursive Query (Client $\rightarrow$ Resolver):** From your device's perspective, the query is **recursive**. You ask the resolver one question (*"What is the IP?"*) and expect a single final answer. Your device does not interact directly with Root, TLD, or Authoritative servers.
- **Iterative Query (Resolver $\rightarrow$ Hierarchy):** From the resolver's perspective, the queries it makes to Root, TLD, and Authoritative servers are **iterative**. Each server responds: *"I don't know the exact IP, but ask this next server."* The resolver steps through the chain hop-by-hop until it gets the answer.

> **Key Distinction:** The overall lookup is **recursive from the client side** and **iterative underneath at the resolver layer**.

---

## Caching and TTL (Time To Live)

Caching prevents performing the full multi-hop lookup on every single web request:

- **TTL Value:** Every DNS record includes a **Time To Live (TTL)** value specifying how long it can be cached in seconds before a fresh lookup is required.
- **Cache Locations:** Browsers, operating systems, and recursive resolvers all cache DNS records according to their TTL.
- **Short TTL:** Record changes propagate faster globally, but causes more frequent lookups (slightly higher average latency and server load).
- **Long TTL:** Ultra-fast lookups due to heavy caching, but infrastructure updates take longer to reflect globally.

> **Real-World Example:**
> When updating a `CNAME` or `A` record for a custom domain (like `ajaiiii.cloud` on Hostinger), changes do not reflect instantly worldwide. This propagation delay occurs because resolvers globally continue serving their old cached answer until their cached TTL expires.

---

## The DNS Hierarchy Funnel

![DNS Hierarchy Funnel Diagram](../image/dns-hierarchy.png)

The DNS architecture operates as a narrowing funnel:
$$\text{Root Server (Which TLD?)} \longrightarrow \text{TLD Server (Which Domain?)} \longrightarrow \text{Authoritative Server (Actual IP)}$$

- **Root:** Directs `.com` requests to Verisign's `.com` TLD servers.
- **TLD:** Directs `example.com` requests to the domain's Authoritative Name Server.
- **Authoritative:** Returns the actual destination IP (`93.184.216.34`).

---

## Public DNS Resolvers (8.8.8.8 & 1.1.1.1)

Public resolvers sit in the **Recursive Resolver** position in the chain:

- **`8.8.8.8` & `8.8.4.4`:** Google Public DNS
- **`1.1.1.1` & `1.0.0.1`:** Cloudflare DNS

### Why Users Switch to Public Resolvers:
1. **Faster Performance:** Superior global caching infrastructure and lower latency than small ISP resolvers.
2. **Privacy:** Avoids ISP query logging and monetization of DNS browsing data.
3. **Reliability:** Higher availability than local ISP DNS servers.

---

## DNS Deep Dive & Frequently Asked Questions (Q&A)

### Q1: Are there really ONLY 13 root servers in the world?

**No, not 13 physical computers.** There are only 13 IP addresses / lettered identities ($A$ through $M$), but behind those 13 addresses are over **1,700 physical servers** distributed across the globe.

- **Why only 13 addresses?** When DNS was created in the 1980s, the original UDP packet size limit for DNS queries was **512 bytes**. That small space could fit only the hostnames and IP addresses of 13 root authorities.
- **How it works today (Anycast Routing):** When you query `k.root-servers.net`, you don't connect to a single machine in London or the US. Using **Anycast routing**, hundreds of duplicate servers worldwide share that exact same IP address, and your network automatically routes your query to the geographically closest instance (e.g., in Mumbai or Chennai).

### Q2: Is there only one Authoritative DNS Server, or millions?

There are **millions of separate Authoritative Servers** all over the world.

- No single master server holds all DNS records — that would be impossible to maintain and would instantly crash the global internet.
- Every domain owner picks or runs their own authoritative server (e.g., Amazon Route 53, Cloudflare, GoDaddy, or a self-hosted BIND/Linux server).
- When you register `mycoolapp.com` on GoDaddy or AWS, only your assigned name servers hold your official DNS records.

### Q3: If TLD just points to Authoritative, why can't the Resolver ask the Authoritative Server directly?

Because the Resolver **has no clue who the Authoritative Server is until it asks the TLD server!**

Think of it like trying to call someone named *"Rahul"* in Tokyo without knowing his phone number or street address:

```
Step 1: Ask Global Country Directory (Root):
        "Where do I find .com?"
        ──► Root replies: "Go ask the .com registry (TLD Server)."

Step 2: Ask .com Registry (TLD):
        "Who holds the official records for example.com?"
        ──► TLD replies: "Go ask Cloudflare at ns1.cloudflare.com (Authoritative Server)."

Step 3: Ask Cloudflare (Authoritative Server):
        "What is the exact IP for example.com?"
        ──► Cloudflare replies: "93.184.216.34" (The final answer).
```

If the resolver tried to skip steps 1 and 2, it wouldn't know which of the **millions** of Authoritative servers on Earth holds the record for `example.com`.

### Q4: What are the two distinct roles Cloudflare plays in DNS and Networking?

Cloudflare wears two completely different hats depending on how it is configured:

1. **Role 1: Cloudflare as a Public Resolver (`1.1.1.1`)**
   - Sits on the client side as a recursive resolver replacing your ISP DNS.
2. **Role 2: Cloudflare as an Authoritative DNS + CDN / Reverse Proxy / WAF**
   - Sits on the server side ("domain behind Cloudflare"). Cloudflare becomes the authoritative DNS server and proxies all incoming web traffic through its global network.

### Q5: Why does a website that was previously unreachable or showing errors suddenly become reachable when put behind Cloudflare or accessed via Cloudflare DNS?

There are 4 main technical reasons why this happens:

#### 1. ISP DNS Blocking / Censorship Bypass
- **The Problem:** Your local ISP's default DNS resolver might be misconfigured, offline, or actively blocking/poisoning DNS responses for a website (returning `NXDOMAIN` or `0.0.0.0`).
- **The Solution:** Switching your DNS resolver to Cloudflare (`1.1.1.1`) bypasses the ISP's broken resolver, fetching the correct IP directly from the clean authoritative source.

#### 2. CDN Caching & Reverse Proxying
- **The Problem:** The origin server hosting the website might be overloaded, experiencing high latency, or dropping direct TCP connections.
- **The Solution:** When a domain is put behind Cloudflare's proxy (Orange Cloud enabled), user traffic connects to **Cloudflare's Edge IP**, not the origin IP. Cloudflare serves cached pages directly from its edge nodes instantly, even if the origin server is slow or momentarily unreachable.

#### 3. Optimized Network Routing
- **The Problem:** Public ISP routing between a user and a distant web server can suffer from broken fiber links or congested BGP routes.
- **The Solution:** Cloudflare routes traffic over its private, optimized global backbone network (Argo Smart Routing), bypassing congested public internet hops.

#### 4. DDoS Mitigation & Web Application Firewall (WAF)
- **The Problem:** A website may be un-reachable because it is under an active DDoS attack, overwhelming its CPU and bandwidth.
- **The Solution:** Placing the site behind Cloudflare hides the origin IP. Cloudflare absorbs gigabits of malicious DDoS traffic at its edge and passes only clean HTTP requests to the origin server, bringing an unresponsive site back online immediately.