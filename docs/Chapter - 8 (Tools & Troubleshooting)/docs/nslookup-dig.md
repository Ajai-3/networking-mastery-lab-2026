# nslookup & dig — DNS Query & Diagnostic Tools

## Covered Topics

- [Quick-Start (The 3 Ws)](#quick-start-the-3-ws)
- [What Problem DNS Query Tools Solve](#what-problem-dns-query-tools-solve)
- [nslookup — Quick & Cross-Platform DNS Lookup](#nslookup--quick--cross-platform-dns-lookup)
- [dig — Domain Information Groper (DevOps Standard)](#dig--domain-information-groper-devops-standard)
- [Querying Specific DNS Record Types](#querying-specific-dns-record-types)
- [Tracing Multi-Hop CNAME Chains (ArtChain → Vercel)](#tracing-multi-hop-cname-chains-artchain--vercel)
- [nslookup vs. dig Comparison Table](#nslookup-vs-dig-comparison-table)

---

## Quick-Start (The 3 Ws)

### nslookup
- **What it does:** Checks what IP address a domain name resolves to (Basic DNS lookup).
- **Why we use it:** To quickly confirm if a DNS change took effect or rule DNS in/out as the problem.
- **When to use it:** You just updated a DNS record and want to check if it's live yet, or a site isn't loading and you want to quickly check if DNS is resolving correctly before looking elsewhere.

### dig
- **What it does:** Performs deep DNS queries showing full record info, TTL timers, response times, and the complete resolution chain.
- **Why we use it:** Provides the raw, complete DNS protocol details that `nslookup` hides.
- **When to use it:** `nslookup` isn't giving enough detail — e.g., checking exact TTL countdowns before record changes propagate, or tracing a multi-hop CNAME chain (like `ArtChain` $\rightarrow$ `Vercel`) to see every step rather than just the final IP.

---

## What Problem DNS Query Tools Solve

When a website or API endpoint fails to load, the issue is frequently a **DNS resolution failure**.

`nslookup` and `dig` allow you to directly query DNS resolvers, inspect cached records, test specific nameservers (like Cloudflare `1.1.1.1` vs. Google `8.8.8.8`), and verify DNS records (A, CNAME, MX, TXT) without relying on browser caching.

---

## nslookup — Quick & Cross-Platform DNS Lookup

`nslookup` is pre-installed on Linux, macOS, and Windows.

```bash
# Basic domain lookup (Uses system's default DNS resolver)
nslookup example.com

# Query a specific DNS resolver (e.g., Cloudflare 1.1.1.1)
nslookup example.com 1.1.1.1
```

### Sample Output:
```text
Server:		1.1.1.1
Address:	1.1.1.1#53

Non-authoritative answer:
Name:	example.com
Address: 93.184.216.34
```

---

## dig — Domain Information Groper (DevOps Standard)

`dig` is the primary CLI tool used by DevOps engineers and sysadmins. It provides detailed, raw DNS response headers, TTL values, and authoritative flags.

```bash
# Basic query
dig example.com

# Short output (Returns only IP address)
dig example.com +short
```

### Sample Output Breakdown:
```text
;; ANSWER SECTION:
example.com.		300	IN	A	93.184.216.34
```
- **`300`:** Remaining DNS TTL in seconds.
- **`IN`:** Internet class.
- **`A`:** Record type (IPv4 address).
- **`93.184.216.34`:** Resolved IP address.

---

## Querying Specific DNS Record Types

Both tools allow filtering by specific DNS record types learned in [dns-record-types.md](../../Chapter%20-%204%20%28DNS%29/docs/dns-record-types.md):

| Record Type | dig Command | nslookup Command |
| :--- | :--- | :--- |
| **IPv4 Address (A)** | `dig example.com A` | `nslookup -type=A example.com` |
| **IPv6 Address (AAAA)** | `dig example.com AAAA` | `nslookup -type=AAAA example.com` |
| **Mail Server (MX)** | `dig example.com MX` | `nslookup -type=MX example.com` |
| **Canonical Name (CNAME)** | `dig app.example.com CNAME` | `nslookup -type=CNAME app.example.com` |
| **Verification / Text (TXT)**| `dig example.com TXT` | `nslookup -type=TXT example.com` |

---

## Tracing Multi-Hop CNAME Chains (ArtChain → Vercel)

When hosting a custom domain like `artchain.com` on cloud platforms like Vercel, AWS CloudFront, or Cloudflare, DNS uses CNAME aliases:

```bash
dig artchain.com CNAME
```

### Output Trace:
1. `artchain.com` $\rightarrow$ Alias CNAME pointing to `cname.vercel-dns.com`.
2. `cname.vercel-dns.com` $\rightarrow$ Resolves to Vercel's Anycast IP (`76.76.21.21`).

While `nslookup` only prints `76.76.21.21`, `dig` reveals every step in the CNAME chain so you can verify if your alias is pointing to the correct cloud host target!

---

## nslookup vs. dig Comparison Table

| Feature | nslookup | dig |
| :--- | :--- | :--- |
| **Primary Audience** | Quick checks & Windows users | Advanced DevOps / Linux Engineers |
| **Default Output** | Formatted summary | Full DNS wire protocol output |
| **CNAME Multi-Hop Detail**| Shows final IP | Shows full CNAME alias chain |
| **Hierarchy Trace** | Not supported | Supported (`+trace`) |
| **Scripting Utility** | Basic | High (`+short` flag) |
