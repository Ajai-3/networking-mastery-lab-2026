# Chapter 4: DNS (Domain Name System)

Welcome to Chapter 4 of the Networking Mastery Lab. This chapter covers the **Domain Name System (DNS)** — the distributed, hierarchical system responsible for translating human-readable domain names into IP addresses, managing record types, resolving multi-hop queries, and diagnosing domain issues in cloud environments.

---

## Covered Topics

- [**DNS Basics**](docs/dns-basics.md)
  - Core problem DNS solves (Domain Name $\rightarrow$ IP Address translation)
  - Why domain names are essential for dynamic cloud infrastructure
  - High-level browser request flow and Layer 4 UDP/TCP (Port 53) transport
  - Fundamental terms: Domain Names, Resolvers, Records, Authoritative Name Servers
  - Real-world analogy: The Librarian and Official Ledger

- [**DNS Record Types**](docs/dns-record-types.md)
  - Detailed breakdown of core record types: `A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `PTR`
  - CNAME restrictions and MX priority values (lower number = higher priority)
  - Domain ownership verification and email security (`SPF`/`DKIM` TXT records)
  - Reverse DNS lookups (`PTR` records) and anti-spam verification
  - Quick-reference summary table of all DNS record types

- [**DNS Resolution Process**](docs/dns-resolution-process.md)
  - Step-by-step multi-hop resolution flow (Browser Cache $\rightarrow$ Resolver $\rightarrow$ Root $\rightarrow$ TLD $\rightarrow$ Authoritative)
  - **Recursive vs. Iterative Queries** (Client-side recursive vs. Resolver-side iterative)
  - Caching mechanics and Time To Live (TTL) propagation delays (e.g., Hostinger `ajaiiii.cloud`)
  - The 13 Root Server identities ($A$–$M$), 512-byte UDP limit history, 1,700+ physical Anycast instances
  - Public Resolvers (`8.8.8.8`, `1.1.1.1`) vs. ISP Default Resolvers
  - Deep-dive Q&A: Cloudflare roles (Resolver vs. Authoritative/CDN/Proxy/WAF) and resolving unreachable websites

- [**DNS Troubleshooting & Diagnostic Tools**](docs/dns-troubleshooting.md)
  - Real-world error scenarios: `NXDOMAIN`, global propagation delays, local DNS cache flushing
  - Hands-on experience: AWS ACM SSL certificate CNAME validation hurdles
  - Diagnostic CLI toolbelt: `ping`, `nslookup`, `dig` (including `dig +trace`), `curl -I`, and `whois`
  - Isolating failure modes: DNS resolution errors vs. Web server application failures
