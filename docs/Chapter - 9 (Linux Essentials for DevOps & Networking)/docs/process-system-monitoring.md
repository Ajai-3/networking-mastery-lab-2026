# Process & System Monitoring

## Covered Topics

- [Quick-Start (The 3 Ws)](#quick-start-the-3-ws)
- [ps & ps aux — List Running Processes](#ps--ps-aux--list-running-processes)
- [top & htop — Real-Time Resource Usage Monitoring](#top--htop--real-time-resource-usage-monitoring)
- [kill & kill -9 — Terminate Stuck Processes](#kill--kill--9--terminate-stuck-processes)
- [df -h — Disk Space Usage Breakdown](#df--h--disk-space-usage-breakdown)
- [du -sh — Folder & File Disk Consumption](#du--sh--folder--file-disk-consumption)
- [free -h — RAM Memory Usage](#free--h--ram-memory-usage)

---

## Quick-Start (The 3 Ws)

- **What is it?** System diagnostic utilities used to inspect CPU usage, RAM memory, disk storage, and active running processes.
- **Why do we use it?** Servers frequently crash or slow down due to high CPU load, memory leaks, or running out of disk space.
- **When do we use it?** When an alert fires in production or a server becomes slow, unresponsive, or fails to create files.

---

## ps & ps aux — List Running Processes

- **What it does:** Displays a snapshot of currently active processes running on the system.
- **Why we use it:** To check if a background daemon (like Nginx, Docker, or Node) is running and find its Process ID (PID).
- **When to use it:** Verifying service startup or searching for runaway scripts.

```bash
# List all running processes with user, CPU, memory, and PID details
ps aux

# Combine with grep to check if Nginx is running
ps aux | grep nginx
```

---

## top & htop — Real-Time Resource Usage Monitoring

- **What it does:** Displays an interactive, real-time dashboard of system CPU usage, RAM consumption, load average, and top resource-consuming processes.
- **Why we use it:** Instantly identifies which specific process is spiking CPU usage to 100% or leaking memory.
- **When to use it:** When a server feels slow or responsive load average spikes. *(`htop` is a modern, colorized interactive upgrade over `top`).*

```bash
# Standard live monitoring tool (Pre-installed everywhere)
top

# Interactive enhanced monitoring tool (Press q to exit)
htop
```

---

## kill & kill -9 — Terminate Stuck Processes

- **What it does:** Sends a signal to terminate a running process by its Process ID (PID).
- **Why we use it:** Stops hung, frozen, or runaway processes that are consuming system resources or blocking network ports.
- **When to use it:** 
  - `kill <PID>`: Sends `SIGTERM` (Signal 15) — requests clean shutdown (graceful).
  - `kill -9 <PID>`: Sends `SIGKILL` (Signal 9) — **forcefully kills the process immediately**. *Use `-9` as a last resort when graceful kill fails.*

```bash
# Graceful termination request
kill 4567

# Forceful immediate termination (Last resort)
sudo kill -9 4567
```

---

## df -h — Disk Space Usage Breakdown

- **What it does:** Displays total, used, and available disk space across all mounted filesystems in **human-readable format** (`GB/MB`).
- **Why we use it:** **Full disk storage is one of the most common real-world production outage causes.** When disk hits 100%, databases crash and log writing fails.
- **When to use it:** First diagnostic command when a server reports write errors or database crashes.

```bash
df -h
```

---

## du -sh — Folder & File Disk Consumption

- **What it does:** Calculates the disk space consumed by a specific file or folder.
- **Why we use it:** Once `df -h` tells you a disk partition is 100% full, `du -sh` helps you drill down to locate **which specific directory is eating all the space**.
- **When to use it:** Hunting down massive log folders (`/var/log`) or old docker cache build files.

```bash
# Summary size of current directory
du -sh .

# List sizes of all subdirectories in /var sorted
sudo du -sh /var/*
```

---

## free -h — RAM Memory Usage

- **What it does:** Displays total, used, free, and available physical RAM and Swap memory in human-readable units.
- **Why we use it:** To verify if a server is running low on RAM memory or resorting to slow Swap disk memory.
- **When to use it:** Suspecting Out-Of-Memory (OOM) killer crashes or sizing Kubernetes container memory limits.

```bash
free -h
```
