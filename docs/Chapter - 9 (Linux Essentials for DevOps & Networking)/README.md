# Chapter 9: Linux Essentials for DevOps & Networking

Welcome to Chapter 9 of the Networking Mastery Lab. This chapter covers the **core Linux command-line tools, file management, process monitoring, and system administration skills** required for DevOps, Kubernetes, and Cloud Engineering.

---

## Priority Order for DevOps / Kubernetes Interviews

If you are short on time before a DevOps/Kubernetes interview, prioritize studying in this exact order:

1. **Navigation + File Basics (`ls -la`, `cd`, `find`):** Table stakes; assumed base knowledge.
2. **Log Inspection (`grep`, `tail -f`, `less`):** Log analysis is a daily DevOps troubleshooting task.
3. **Service Management (`systemctl`, `journalctl`):** Controlling services and reading crash logs.
4. **Process & Resource Checks (`ps aux`, `top`/`htop`, `df -h`, `free -h`):** Basic server health troubleshooting and OOM debugging.
5. **Networking Commands (`curl`, `ss`, `scp`, `dig`):** Mastered deeply throughout Chapters 4–8.

---

## Covered Topics

- [**1. Navigation & File Basics**](docs/navigation-file-basics.md)
  - `pwd`, `ls -la`, `cd`, `mkdir -p`, `rmdir`, `touch`, `cp -r`, `mv`, `rm -rf`, `find`

- [**2. Viewing & Editing Files**](docs/viewing-editing-files.md)
  - `cat`, `less`, `more`, `head`, `tail -f` (live log streaming), `nano`, `vim` (Insert, `:wq`), `grep -rn`

- [**3. Permissions & Ownership**](docs/permissions-ownership.md)
  - Linux `rwx` permission structure (Numeric 750 vs 400), `chmod +x`, `chown -R`, `sudo` elevated access

- [**4. Process & System Monitoring**](docs/process-system-monitoring.md)
  - `ps aux`, `top` / `htop` live resource dashboards, `kill -9` force termination, `df -h` disk space checks, `du -sh` folder sizing, `free -h` RAM memory

- [**5. Networking Commands for Linux Admins**](docs/networking-commands.md)
  - `curl -I`, `wget`, `sudo ss -tulpn` open port auditing, `scp` secure file transfers over SSH, links to `ping`/`traceroute`/`dig`

- [**6. Package & Service Management**](docs/package-service-management.md)
  - `apt` / `yum` / `dnf` package installation, `systemctl` (`status`, `start`, `restart`, `enable`), `journalctl -u service -f` crash logging

- [**7. Compression & Archives**](docs/compression-archives.md)
  - `tar -xzvf` / `tar -czvf` Linux archive management, `zip` / `unzip`
