# Networking Commands for Linux Admins

## Covered Topics

- [Quick-Start (The 3 Ws)](#quick-start-the-3-ws)
- [curl & wget — HTTP Requests & File Downloads](#curl--wget--http-requests--file-downloads)
- [ss — Socket Statistics & Open Port Auditing](#ss--socket-statistics--open-port-auditing)
- [ping, traceroute, nslookup, & dig Summary](#ping-traceroute-nslookup--dig-summary)
- [scp — Secure Copy Protocol over SSH](#scp--secure-copy-protocol-over-ssh)

---

## Quick-Start (The 3 Ws)

- **What is it?** Command-line networking tools used to send HTTP requests, audit open listening ports, transfer files between servers, and diagnose connectivity.
- **Why do we use it?** Connects directly to everything learned in Chapters 4–8; validates network configuration and remote server health.
- **When do we use it?** Downloading packages, verifying API endpoints, or transferring build artifacts over SSH.

---

## curl & wget — HTTP Requests & File Downloads

- **What it does:** `curl` sends custom HTTP/HTTPS/FTP requests and outputs responses; `wget` is a dedicated non-interactive web downloader.
- **Why we use it:** `curl` is the **most reliable Layer 7 test** for checking web applications, APIs, and HTTP status headers (`200 OK`, `502 Bad Gateway`).
- **When to use it:** 
  - `curl -I https://example.com`: Checking HTTP response headers.
  - `wget https://example.com/installer.sh`: Downloading a script or binary archive directly to the server.

```bash
# Fetch HTTP response headers only (-I)
curl -I https://example.com

# Send POST request with JSON payload (-X POST -H -d)
curl -X POST https://api.example.com/v1/login \
     -H "Content-Type: application/json" \
     -d '{"username":"admin"}'

# Download a remote file
wget https://releases.hashicorp.com/terraform/1.5.0/terraform_1.5.0_linux_amd64.zip
```

---

## ss — Socket Statistics & Open Port Auditing

- **What it does:** Modern Linux replacement for `netstat`; inspects open network sockets, listening ports, and owning PIDs.
- **Why we use it:** Instantly reveals if an application is correctly bound to its expected port (`Port 80`, `Port 443`, `Port 8080`).
- **When to use it:** Troubleshooting `"Connection Refused"` or `"Port already in use"` errors.

```bash
# List all listening TCP/UDP sockets with PIDs in numeric format
sudo ss -tulpn
```

---

## ping, traceroute, nslookup, & dig Summary

*(Detailed guides covered in [Chapter 8](../../Chapter%20-%208%20%28Tools%20%26%20Troubleshooting%29/README.md))*:

- **`ping`:** Checks Layer 3 reachability & RTT latency using ICMP (*Remember: CDNs like Vercel block ICMP!*).
- **`traceroute`:** Maps step-by-step router hops to locate network failure points using TTL expiration.
- **`nslookup`:** Basic DNS lookup tool for checking domain IP resolution.
- **`dig`:** Advanced DNS protocol inspector for checking TTL countdowns and tracing multi-hop CNAME alias chains (`ArtChain` $\rightarrow$ `Vercel`).

---

## scp — Secure Copy Protocol over SSH

- **What it does:** Copies files or directories securely between local and remote hosts over an encrypted SSH connection.
- **Why we use it:** Fast, simple command-line file transfer between servers without needing an FTP server.
- **When to use it:** Pushing a local build artifact, configuration file, or SSL certificate up to a remote server (commonly used in GitHub Actions automation pipelines like `appleboy/scp-action`).

```bash
# Copy local file TO remote server
scp -i ~/.ssh/id_rsa main.tar.gz ubuntu@203.0.113.45:/var/www/

# Copy remote file FROM server to local machine
scp ubuntu@203.0.113.45:/var/log/nginx/error.log ./local_error.log
```
