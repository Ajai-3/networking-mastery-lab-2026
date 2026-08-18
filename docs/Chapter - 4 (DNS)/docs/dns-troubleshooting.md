# DNS Troubleshooting & Diagnostic Tools

## Covered Topics

- [Common Real-World DNS Scenarios](#common-real-world-dns-scenarios)
- [Essential DNS Diagnostic Tools](#essential-dns-diagnostic-tools)

---

## Common Real-World DNS Scenarios

Real scenarios, what causes them, and how to actually diagnose them:

### 1. "Site Not Reachable" / `DNS_PROBE_FINISHED_NXDOMAIN`
- **Cause:** DNS lookup failed — domain doesn't resolve at all (`NXDOMAIN` = Non-Existent Domain).
- **Check:** Is the domain spelled correctly? Does it actually exist? Has domain registration expired?
- **Tool:** `nslookup example.com` or `dig example.com`. If it returns no answer, DNS itself is the problem, not your local network or web server.

### 2. Site Loads for Some People, But Not Others
- **Cause:** Usually **DNS propagation delay**. You changed a record (`A`, `CNAME`) recently, and different resolvers around the world still serve the old cached value because their TTL hasn't expired yet.
- **Check:** Run `dig example.com` from different locations or use global checker tools (like `whatsmydns.net`) to see if answers differ globally.
- **Fix:** Wait for the TTL to expire. There is nothing to actively "fix" — this is expected caching behavior, not a bug.

### 3. Updated a DNS Record, But Still Seeing the Old Value Locally
- **Cause:** Local DNS cache (your OS or browser cache) hasn't refreshed yet.
- **Fix:** Flush your local DNS cache manually rather than waiting:
  - **Windows:** `ipconfig /flushdns`
  - **Mac:** `sudo dscacheutil -flushcache`
  - **Linux:** `sudo systemd-resolve --flush-caches`

### 4. ACM / SSL Certificate Validation Stuck (Pending)
- **Real-World Experience (`ajaiiii.cloud`):** AWS ACM needed a `CNAME` record for domain validation, but Hostinger doesn't support Route 53-style automated nameserver delegation, so it had to be added manually in Hostinger's DNS panel.
- **General Lesson:** Certificate validation via DNS depends on the exact `CNAME`/`TXT` record propagating. If validation is stuck in "pending", verify that the exact record name and value (often long and easy to mistype) were added correctly, and give it time to propagate.

### 5. Reverse DNS Lookup Issues (`PTR` Records)
- **Symptom:** Outbound email going straight to spam, or a server failing security checks.
- **Cause:** Many receiving mail servers check that an IP address has a valid `PTR` record (reverse DNS) matching the sending domain. Missing or mismatched `PTR` records are a primary cause of legitimate email getting flagged as spam.

### 6. Site Unreachable After Connecting to a VPN / Cloudflare WARP
- **Cause:** Some websites block or challenge traffic coming from proxy/VPN IP ranges (including Cloudflare WARP). This causes unreachability that has nothing to do with your actual DNS setup.

---

## Essential DNS Diagnostic Tools

These are the core commands and hands-on diagnostic tools you actually use when troubleshooting DNS:

### 1. `ping` — Basic Reachability & IP Resolution Check

```bash
ping example.com
```

- **Purpose:** Sends ICMP echo requests to the target, showing round-trip response latency.
- **Useful Side Effect:** Displays the exact IP address `example.com` resolved to right at the top of the output. Quick way to confirm DNS is resolving.
- **Limitation:** Doesn't explain *why* something is broken if it fails.
- > **Note:** Many production servers block ICMP (`ping`) for security reasons — a failed ping does **not** automatically mean the website is offline.

---

### 2. `nslookup` — Query DNS Directly

```bash
nslookup example.com
```

- **Purpose:** Displays DNS resolution results directly — showing which resolver answered and what IP returned.
- **Querying Specific Record Types:**
  ```bash
  nslookup -type=MX example.com
  nslookup -type=TXT example.com
  ```
- **Use Case:** Great for quickly checking if a specific DNS record exists.

---

### 3. `dig` — Deep DNS Analysis (DevOps & Sysadmin Standard)

```bash
dig example.com
```

- **Purpose:** Displays full technical details: record type, TTL values, which authoritative server answered, and query time.
- **Querying Specific Record Types:**
  ```bash
  dig example.com MX
  dig example.com TXT
  dig example.com NS
  ```
- **Tracing Full Resolution Chain:**
  ```bash
  dig +trace example.com
  ```
  *(This command traces the entire recursive/iterative hierarchy from Root $\rightarrow$ TLD $\rightarrow$ Authoritative server in action).*

---

### 4. `curl` — Separate DNS Errors from Web Server Errors

```bash
curl -I example.com
```

- **Purpose:** The `-I` flag fetches only the HTTP response headers (fast, doesn't download full page content).
- **Use Case:** Confirms that DNS resolved **and** the web server responded with an HTTP status code.
- **Key Insight:** Helps isolate two completely different failure modes:
  - **DNS Broken:** `nslookup`/`dig` fail to resolve an IP.
  - **Web Server Broken:** `nslookup`/`dig` succeed, but `curl` fails or returns 5xx server errors because the web application itself is down or misconfigured.

---

### 5. `whois` — Check Domain Registration Status

```bash
whois example.com
```

- **Purpose:** Checks domain registration info (registrar, expiration date, name servers).
- **Use Case:** Useful for verifying whether a domain name has expired or lapsed in registration.

