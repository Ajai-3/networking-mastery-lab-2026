# Package & Service Management

## Covered Topics

- [Quick-Start (The 3 Ws)](#quick-start-the-3-ws)
- [apt / yum / dnf — Linux Package Managers](#apt--yum--dnf--linux-package-managers)
- [systemctl — Managing systemd Services](#systemctl--managing-systemd-services)
- [journalctl — Inspecting systemd Logs](#journalctl--inspecting-systemd-logs)

---

## Quick-Start (The 3 Ws)

- **What is it?** System administration tools used to install software packages (`apt`/`yum`), manage background daemons (`systemctl`), and view system logs (`journalctl`).
- **Why do we use it?** Almost every background service on modern Linux servers (Docker, Nginx, PostgreSQL, Kubelet) is managed by `systemd`.
- **When do we use it?** Server provision, package updates, starting services, and investigating service crashes.

---

## apt / yum / dnf — Linux Package Managers

- **What it does:** Downloads, installs, updates, and removes software packages and dependencies from official repositories.
- **Why we use it:** Centralized software management without manually compiling source code.
- **Distro Variations:**
  - **`apt` / `apt-get`:** Debian, Ubuntu, Linux Mint.
  - **`yum` / `dnf`:** RHEL, CentOS, Rocky Linux, Amazon Linux 2023.
- **When to use it:** Installing web servers (`nginx`), container runtimes (`docker.io`), or CLI tools (`git`, `curl`).

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install -y nginx

# RHEL / Amazon Linux
sudo dnf install -y nginx
```

---

## systemctl — Managing systemd Services

- **What it does:** Controls the `systemd` init system to start, stop, restart, enable, or check the status of background services.
- **Why we use it:** Critical DevOps skill — controls application lifecycle and ensures services start automatically on server reboot.
- **When to use it:** Starting Nginx, enabling Docker on boot, or checking why a service failed to launch.

```bash
# Check service status (Active/Running vs Failed)
systemctl status nginx

# Start a service
sudo systemctl start nginx

# Stop a service
sudo systemctl stop nginx

# Restart a service after configuration changes
sudo systemctl restart nginx

# Enable service to start automatically on server boot
sudo systemctl enable nginx
```

---

## journalctl — Inspecting systemd Logs

- **What it does:** Queries the `systemd-journald` log daemon to view centralized system and service log messages.
- **Why we use it:** When a service crashes (`systemctl status` shows `failed`), `journalctl` shows the exact error message thrown during startup.
- **When to use it:** Debugging service crash loops or tailing live service logs in real time.

```bash
# View logs for a specific service (e.g. nginx)
journalctl -u nginx

# Follow live log output for a service in real-time (-f)
journalctl -u nginx -f

# View logs for the current boot only (-b)
journalctl -b -u docker
```
