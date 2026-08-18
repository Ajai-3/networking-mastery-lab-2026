# Chapter 8: Network Tools & Troubleshooting Playbook

Welcome to Chapter 8 of the Networking Mastery Lab. This chapter covers essential **Command-Line Diagnostic Tools (`nslookup`, `dig`, `ping`, `traceroute`, `netstat`, `curl`)** and real-world troubleshooting playbooks.

---

## Tool Overview & Quick Cheat Sheet

| Tool | Primary Function | Limitations / Gotchas | Best Used When... |
| :--- | :--- | :--- | :--- |
| **`nslookup`** | Basic DNS lookup (Domain $\rightarrow$ IP). | Gives simple summary only; no TTL trace. | You just updated a DNS record and want a fast check to see if it's live, or ruling DNS in/out as the problem. |
| **`dig`** | Advanced DNS lookup & protocol inspection. | Linux/DevOps CLI primary tool. | You need full record details, exact TTL countdowns, or tracing multi-hop CNAME chains (e.g. `ArtChain` $\rightarrow$ `Vercel`). |
| **`ping`** | Tests Layer 3 reachability & RTT latency using ICMP. | **CDNs/Cloud servers intentionally block ICMP** (e.g., Vercel drops ping). | Quick first check if a host is alive — **only trust a successful ping**; never trust a failed ping as proof a site is down. |
| **`traceroute`** | Maps step-by-step router hops along packet path. | Same ICMP limitation as ping (`* * *` output can mean ICMP blocking). | A site is genuinely unreachable (confirmed by `curl`) and you need to see where it breaks (ISP vs. backbone vs. destination). |
| **`netstat` / `ss`** | Inspects active connections & listening ports on **local machine**. | Local server check only (not remote). | Confirming your server app is bound to the right port, or spotting unexpected open ports/PIDs during security audits. |
| **`curl`** | Sends actual HTTP/HTTPS requests & receives real responses. | Tests Layer 7 application protocol, not Layer 3 ICMP. | **Definitive answer** on whether a site/API genuinely works after deployment or DNS changes when `ping`/`traceroute` give misleading results. |

---

## Covered Topics

- [**nslookup & dig — DNS Query & Diagnostic Tools**](docs/nslookup-dig.md)
  - `nslookup`: Quick domain IP checks and confirming DNS propagation.
  - `dig`: Detailed DNS record inspection, TTL tracking, and multi-hop CNAME chain resolution (e.g. `ArtChain` $\rightarrow$ `Vercel`).

- [**ping — Network Connectivity & Latency Diagnostic Tool**](docs/ping.md)
  - ICMP Echo Request/Reply latency measurement.
  - Why modern CDNs/cloud hosts (Vercel) block ICMP, and why failed pings can be misleading.

- [**traceroute — Network Path & Hop Diagnostic Tool**](docs/traceroute.md)
  - Mapping step-by-step router hops using the TTL trick.
  - Diagnosing ISP vs. middle-network vs. destination connection drops.

- [**netstat & ss — Active Network Connections & Port Monitoring**](docs/netstat.md)
  - Auditing listening ports and Process IDs (`sudo ss -tulpn`).
  - Resolving port binding conflicts (`Port 8080 already in use`).

- [**Real-World Network Troubleshooting Playbook & `curl`**](docs/common-scenarios.md)
  - Using `curl` for definitive Layer 7 HTTP/HTTPS validation.
  - 4-step diagnostic methodology & real-world failure scenarios.
