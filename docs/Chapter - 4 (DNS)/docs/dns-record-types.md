# DNS Record Types

## Covered Topics

- [What is a DNS Record?](#what-is-a-dns-record)
- [1. A Record (IPv4 Address)](#1-a-record-ipv4-address)
- [2. AAAA Record (IPv6 Address)](#2-aaaa-record-ipv6-address)
- [3. CNAME Record (Canonical Name)](#3-cname-record-canonical-name)
- [4. MX Record (Mail Exchange)](#4-mx-record-mail-exchange)
- [5. TXT Record (Text Record)](#5-txt-record-text-record)
- [6. NS Record (Name Server)](#6-ns-record-name-server)
- [7. PTR Record (Pointer Record)](#7-ptr-record-pointer-record)
- [Quick Summary Table](#quick-summary-table)

---

## What is a DNS Record?

A DNS record is a single entry in a domain's DNS database — it maps a domain name to some piece of information (usually an IP address, but not always). A single domain typically has many records of different types, not just one.

Below are the core DNS record types you actually need to know:

---

## 1. A Record (IPv4 Address)

Maps a domain name to an IPv4 address.

- **Example:** `example.com` $\rightarrow$ `93.184.216.34`
- **Use Case:** This is the most common record type — when you look up a normal website, this is usually what you're resolving.

---

## 2. AAAA Record (IPv6 Address)

Same as an A record, but for IPv6 addresses instead of IPv4.

- **Example:** `example.com` $\rightarrow$ `2606:2800:220:1:248:1893:25c8:1946`
- **Use Case:** Used to resolve domain names to modern 128-bit IPv6 addresses.

---

## 3. CNAME Record (Canonical Name)

Points a domain name to another domain name, not directly to an IP address.

- **Example:** `www.example.com` $\rightarrow$ `example.com`
- **Use Case:** Useful when you want multiple domain names to resolve through one central domain — if the server IP changes, you only update the single **A Record** it ultimately points to, not every CNAME.
- > **Important Rule:** A CNAME cannot coexist with other record types on the exact same name (e.g., you cannot have a CNAME and an A record for the exact same apex name).

---

## 4. MX Record (Mail Exchange)

Specifies which mail server handles email delivery for the domain.

- **Example:** `example.com MX` $\rightarrow$ `mail.example.com`
- **Priority Mechanism:** Includes a priority value — a **lower number = higher priority**. Multiple MX records let you set up primary and backup mail servers.

---

## 5. TXT Record (Text Record)

Stores arbitrary text data attached to a domain name.

- **Common Real-World Uses:**
  - **Domain Ownership Verification:** Google, AWS, or GitHub asking you to add a specific TXT record string to prove you own the domain.
  - **Email Security:** Holding `SPF` (Sender Policy Framework) and `DKIM` (DomainKeys Identified Mail) records for email spam prevention.

---

## 6. NS Record (Name Server)

Specifies which servers are the **authoritative DNS servers** for that domain — i.e., which servers actually hold the "official" records.

- **Connection:** This connects directly back to the *Authoritative DNS Server* term defined in [dns-basics.md](./dns-basics.md).

---

## 7. PTR Record (Pointer Record)

The exact reverse of an A record — maps an IP address back to a domain name.

- **Use Case:** Used for reverse DNS lookups (`rDNS`). Less commonly asked about at a entry/fresher level, but essential to know it exists.

---

## Quick Summary Table

| Record Type | Maps From | Maps To | Primary Purpose / Example |
| :--- | :--- | :--- | :--- |
| **A** | Domain Name | IPv4 Address | `example.com` $\rightarrow$ `93.184.216.34` |
| **AAAA** | Domain Name | IPv6 Address | `example.com` $\rightarrow$ `2606:2800:...` |
| **CNAME** | Alias Domain | Canonical Domain | `www.example.com` $\rightarrow$ `example.com` |
| **MX** | Domain Name | Mail Server + Priority | Email routing (`mail.example.com`, Priority: 10) |
| **TXT** | Domain Name | Text String | Domain verification, SPF/DKIM security |
| **NS** | Domain Name | Name Server Hostname | Points to Authoritative DNS servers |
| **PTR** | IP Address | Domain Name | Reverse DNS lookup |