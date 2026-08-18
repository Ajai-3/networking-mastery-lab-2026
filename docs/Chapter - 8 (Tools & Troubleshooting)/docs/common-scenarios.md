# Real-World Network Troubleshooting Playbook & curl

## Covered Topics

- [Quick-Start: Why curl is the Ultimate Truth Tool](#quick-start-why-curl-is-the-ultimate-truth-tool)
- [The 4-Step Systematic Troubleshooting Methodology](#the-4-step-systematic-troubleshooting-methodology)
- [Scenario 1: "Cannot Connect to Web Application"](#scenario-1-cannot-connect-to-web-application)
- [Scenario 2: "DNS Resolution Error (NXDOMAIN / Name Not Resolved)"](#scenario-2-dns-resolution-error-nxdomain--name-not-resolved)
- [Scenario 3: "Connection Refused vs. Connection Timeout"](#scenario-3-connection-refused-vs-connection-timeout)
- [Scenario 4: "Port Already in Use"](#scenario-4-port-already-in-use)
- [Troubleshooting Tool Decision Matrix](#troubleshooting-tool-decision-matrix)

---

## Quick-Start: Why curl is the Ultimate Truth Tool

- **What it does:** Sends an actual HTTP/HTTPS request and displays the real server response headers and status codes.
- **Why we use it:** It is the **most reliable way** to confirm a site or API genuinely works because it tests the actual application protocol (HTTP Layer 7) instead of raw ICMP packets.
- **When to use it:** You need the definitive answer on whether a site/API is working — after a deployment, after a DNS change, or whenever `ping` / `traceroute` give misleading results (like when testing your `ArtChain` custom domain hosted on Vercel!).

---

## The 4-Step Systematic Troubleshooting Methodology

When diagnosing network outages in cloud environments (AWS EC2, Kubernetes, On-Premise), follow a strict Layer 3 $\rightarrow$ Layer 4 $\rightarrow$ Layer 7 bottom-up approach:

```
[ Step 1: DNS ] ──► Can domain resolve to an IP address? (dig / nslookup)
       │
[ Step 2: L3 Reachability ] ──► Can IP packets reach target host? (ping / traceroute)
       │
[ Step 3: L4 Port & Firewall ] ──► Is target port open & receiving TCP SYN? (ss / nc)
       │
[ Step 4: L7 Application ] ──► Is web server returning HTTP 200 OK responses? (curl -I)
```

---

## Scenario 1: "Cannot Connect to Web Application"

### Diagnostics Sequence:
1. **Check DNS:** Run `dig app.example.com`. If no IP is returned, fix DNS record.
2. **Check Port & HTTP Response:** Run `curl -I https://app.example.com`.
3. **If Timeout Occurs:** Check firewall / AWS Security Group (Is Port 443 open inbound?).
4. **If 502 Bad Gateway Occurs:** Web server is alive, but backend application process (e.g. Node/Python) is down.

---

## Scenario 2: "DNS Resolution Error (NXDOMAIN / Name Not Resolved)"

### Symptoms:
Browser shows `ERR_NAME_NOT_RESOLVED` or `curl` returns `Could not resolve host`.

### Solution Steps:
1. Test with public resolver: `dig example.com @1.1.1.1`.
   - If `1.1.1.1` returns IP, your local machine's DNS resolver / ISP is caching stale data or broken.
   - If `1.1.1.1` returns `NXDOMAIN`, the domain registrar or authoritative DNS record is missing.

---

## Scenario 3: "Connection Refused vs. Connection Timeout"

Understanding this error message difference isolates the exact failure point immediately:

| Error Message | Root Cause | Solution |
| :--- | :--- | :--- |
| **`Connection Refused`** | Packet reached the target host, but **no application is listening on that port** (sent TCP RST packet back). | Start the application service (e.g. `sudo systemctl start nginx`). |
| **`Connection Timeout`** | Packet was **silent dropped by a firewall / Security Group** before reaching the application. | Update AWS Security Group / firewall to allow inbound traffic on that port. |

---

## Scenario 4: "Port Already in Use"

### Symptoms:
Server application fails to launch: `Error: listen EADDRINUSE: address already in use :::8080`.

### Solution Steps:
```bash
# 1. Identify process ID using the port
sudo ss -tulpn | grep :8080

# 2. Terminate old process
sudo kill -9 <PID>
```

---

## Troubleshooting Tool Decision Matrix

| Problem Scenario | Primary Tool | Secondary Tool |
| :--- | :--- | :--- |
| **Domain name fails to resolve** | `dig example.com` | `nslookup example.com 8.8.8.8` |
| **Test basic Layer 3 connectivity** | `ping 8.8.8.8` | `traceroute 8.8.8.8` |
| **Identify broken router hop along path** | `traceroute example.com` | `mtr example.com` |
| **Definitive HTTP application test** | `curl -I https://example.com` | `curl -v https://example.com` |
| **Check open ports & owning PID** | `sudo ss -tulpn` | `sudo netstat -tulpn` |
