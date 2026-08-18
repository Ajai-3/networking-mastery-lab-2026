# netstat & ss — Active Network Connections & Port Monitoring

## Covered Topics

- [Quick-Start (The 3 Ws)](#quick-start-the-3-ws)
- [What Problem netstat & ss Solve](#what-problem-netstat--ss-solve)
- [netstat Command & Essential Flags](#netstat-command--essential-flags)
- [ss — Socket Statistics (Modern Linux Replacement)](#ss--socket-statistics-modern-linux-replacement)
- [Troubleshooting Use Case: "Who is Listening on Port X?"](#troubleshooting-use-case-who-is-listening-on-port-x)
- [Quick Cheat Sheet (tulpn / tulpen)](#quick-cheat-sheet-tulpn--tulpen)

---

## Quick-Start (The 3 Ws)

- **What it does:** Shows active connections and listening ports **on your own machine** (not a remote lookup like `ping` or `dig`).
- **Why we use it:** To check what services are currently running/bound to your server and find the Process ID (PID) owning a port.
- **When to use it:** Confirming your app is actually bound to the right port, or spotting unexpected open connections/ports during a security audit.

---

## What Problem netstat & ss Solve

When developing or managing servers, common error messages occur:
- `"Address already in use (Port 8080)"`
- `"Connection refused"`

`netstat` (Network Statistics) and `ss` (Socket Statistics) inspect the operating system's internal network sockets to answer:
1. **Which ports are currently listening for incoming connections?**
2. **Which Process ID (PID) or application owns that port?**
3. **What active TCP/UDP connections are currently established?**

---

## netstat Command & Essential Flags

`netstat` displays open network sockets and routing tables:

```bash
# List all listening TCP and UDP sockets with Process IDs (Requires sudo)
sudo netstat -tulpn
```

### Breakdown of `-tulpn` Flags:
- **`-t`:** Include **TCP** sockets.
- **`-u`:** Include **UDP** sockets.
- **`-l`:** Filter for **Listening** ports only.
- **`-p`:** Show Process ID (**PID**) and process name (e.g. `nginx`, `node`).
- **`-n`:** Show raw **numeric** IP addresses and port numbers (avoids slow DNS reverse lookups).

---

## ss — Socket Statistics (Modern Linux Replacement)

On modern Linux distributions, `ss` has replaced `netstat` because it is significantly faster at parsing socket data directly from the Linux kernel.

```bash
# Modern Linux command equivalent to netstat -tulpn
sudo ss -tulpn
```

### Sample Output:
```text
Netid  State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0       511      0.0.0.0:80           0.0.0.0:*          users:(("nginx",pid=1234,fd=6))
tcp    LISTEN  0       128      0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=890,fd=3))
```

---

## Troubleshooting Use Case: "Who is Listening on Port X?"

If your web application fails to start with `"Port 8080 already in use"`:

### Step 1: Find the Process ID (PID)
```bash
sudo ss -tulpn | grep 8080
```
*Output:* `tcp LISTEN 0 128 *:8080 *:* users:(("python3",pid=4567,fd=3))`

### Step 2: Kill the Conflicting Process
```bash
sudo kill -9 4567
```

---

## Quick Cheat Sheet (tulpn / tulpen)

| Goal | Command |
| :--- | :--- |
| **Show all listening ports (Modern Linux)** | `sudo ss -tulpn` |
| **Show all listening ports (Legacy / Mac)** | `sudo netstat -tulpn` |
| **Filter for a specific port (e.g., 443)** | `sudo ss -tulpn \| grep :443` |
| **Show all established active TCP connections** | `ss -t -a state established` |
