# DNS — Domain Name System

## Covered Topics 

- [What Problem DNS Solves](#what-problem-dns-solves)
- [Why Not Just Remember IP Addresses?](#why-not-just-remember-ip-addresses)
- [Basic Flow — What Happens When You Type a URL](#basic-flow--what-happens-when-you-type-a-url)
- [DNS Mostly Uses UDP — Connection to Layer 4](#dns-mostly-uses-udp--connection-to-layer-4)
- [Key Terms to Know Before Going Deeper](#key-terms-to-know-before-going-deeper)

---

## What Problem DNS Solves

Computers communicate using IP addresses (like `142.250.183.14`), not names. But you don't type IP addresses into a browser — you type `google.com`. DNS is the system that translates human-friendly domain names into IP addresses. 

> **Analogy:** Think of it like a phone contact list — you save "Mom" instead of memorizing her actual phone number; DNS does that translation for the internet.

---

## Why Not Just Remember IP Addresses?

Two real reasons, not just convenience:

1. **Hard to Remember:** IP addresses are hard to remember and don't tell you anything about what the service does.
2. **Infrastructure Dynamics:** IP addresses can change (a server moves, gets replaced, scales up with new instances) — but the domain name stays the same. DNS lets the underlying infrastructure change without users needing to know.

---

## Basic Flow — What Happens When You Type a URL

![DNS Basics Diagram](../image/dns-basics.png)

At a high level (we'll go deeper into this in [dns-resolution-process](./dns-resolution-process.md) later):

1. Your browser asks: *"What's the IP address for `example.com`?"*
2. That request goes through a chain of DNS servers until one has the answer.
3. Once found, your device gets the IP address back and connects directly to that IP.

> **Key Takeaway:** DNS itself doesn't carry your actual data (the webpage, etc.) — it just does the name-to-address lookup. Once resolved, your browser talks to the server directly via IP, using TCP/HTTP like normal.

---

## DNS Mostly Uses UDP — Connection to Layer 4

This is a good place to tie in your UDP knowledge: DNS queries are typically small, quick request-response exchanges — you ask a question, you get a short answer back. That's exactly the kind of scenario where **UDP's speed** (no handshake overhead) makes more sense than TCP's reliability guarantees. 

DNS does fall back to **TCP** in some cases (like when a response is too large, or for zone transfers between DNS servers), but the default for a normal lookup is **UDP, typically on Port 53**.

---

## Key Terms to Know Before Going Deeper

- **Domain Name:** The human-readable address (e.g., `example.com`).
- **ISP (Internet Service Provider):** The company providing your internet connection (e.g., Comcast, AT&T, Jio, Airtel). It routes your packets and provides your default DNS resolver.
- **DNS Resolver:** The component (often your ISP or a public service like Google's `8.8.8.8`) that performs the lookup on your behalf.
- **DNS Record:** The actual stored mapping (name → IP, and other data types) — this is the topic of your next file, [dns-record-types.md](./dns-record-types.md).
- **Authoritative DNS Server:** The server that actually holds the "official" record for a domain.

### Real-World Analogy (The Librarian & Ledger)

- **Domain Name** $\rightarrow$ The person/business you want to contact.
- **DNS Resolver** $\rightarrow$ The librarian / assistant. You ask them, *"Find the address for `example.com`."*
- **Authoritative DNS Server** $\rightarrow$ The specific official ledger for that exact domain (e.g., the dedicated book that only `example.com` maintains).
- **DNS Record** $\rightarrow$ The exact line written on that page (e.g., `A Record: 93.184.216.34`).