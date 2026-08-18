# Navigation & File Basics

## Covered Topics

- [Quick-Start (The 3 Ws)](#quick-start-the-3-ws)
- [pwd — Print Working Directory](#pwd--print-working-directory)
- [ls — List Directory Contents](#ls--list-directory-contents)
- [cd — Change Directory](#cd--change-directory)
- [mkdir & rmdir — Create and Remove Directories](#mkdir--rmdir--create-and-remove-directories)
- [touch — Create Empty Files](#touch--create-empty-files)
- [cp, mv, & rm — Copy, Move/Rename, and Delete](#cp-mv--rm--copy-moverename-and-delete)
- [find — Search Files by Name, Type, or Size](#find--search-files-by-name-type-or-size)

---

## Quick-Start (The 3 Ws)

- **What is it?** Essential Linux shell commands used to navigate the filesystem, list directory contents, manipulate files, and locate assets.
- **Why do we use it?** Every DevOps task — from navigating server file paths to deploying app builds — relies on these core commands.
- **When do we use it?** Table-stakes daily knowledge; used immediately upon SSHing into any Linux server.

---

## pwd — Print Working Directory

- **What it does:** Displays the absolute path of the directory you are currently in.
- **Why we use it:** Prevents running accidental commands in the wrong directory when navigating complex server directory trees.
- **When to use it:** When you're lost in the terminal or before running destructive commands (like `rm -rf`).

```bash
pwd
# Output: /var/log/nginx
```

---

## ls — List Directory Contents

- **What it does:** Lists files and subdirectories inside a directory.
- **Why we use it:** To inspect directory contents, check file permissions, ownership, and hidden configuration files (`.env`, `.git`).
- **When to use it:** Constantly — usually the very first command executed upon entering any directory.

```bash
# Basic list
ls

# Long format listing with hidden files (-a) and human-readable sizes (-h)
ls -la
```

---

## cd — Change Directory

- **What it does:** Navigates from your current directory to a specified target directory.
- **Why we use it:** To move around the Linux filesystem.
- **When to use it:** When switching context between application source code, log directories, or configuration folders.

```bash
# Go to specific path
cd /var/www/html

# Go up one directory level
cd ..

# Go straight to user's home directory
cd ~
```

---

## mkdir & rmdir — Create and Remove Directories

- **What it does:** `mkdir` creates new folders; `rmdir` removes empty folders.
- **Why we use it:** To organize project files, scripts, and logs into structured folders.
- **When to use it:** Setting up new application directories, build folders, or cleaning up empty temporary directories.

```bash
# Create nested directory tree (-p)
mkdir -p /opt/myapp/logs

# Remove an empty directory
rmdir /opt/myapp/temp
```

---

## touch — Create Empty Files

- **What it does:** Creates a 0-byte empty file or updates the timestamp of an existing file.
- **Why we use it:** Quickly creates placeholder configuration files, test scripts, or touch triggers.
- **When to use it:** Preparing blank config files (`.env`, `docker-compose.yml`) before editing them in `vim` or `nano`.

```bash
touch /etc/myapp/config.yaml
```

---

## cp, mv, & rm — Copy, Move/Rename, and Delete

- **What it does:** `cp` copies files/folders; `mv` moves or renames files; `rm` deletes files/folders.
- **Why we use it:** Core file management for backups, deployments, and cleanup.
- **When to use it:** 
  - `cp`: Creating a backup copy of a config file before editing (`cp nginx.conf nginx.conf.bak`).
  - `mv`: Renaming a deployment artifact or moving a file to `/tmp`.
  - `rm`: Deleting stale build artifacts or temporary files.

```bash
# Copy directory recursively (-r)
cp -r /var/www/app /var/www/app_backup

# Move or rename file
mv app.js server.js

# Force remove directory and contents (-rf) — USE WITH CAUTION!
rm -rf /tmp/build_cache
```

---

## find — Search Files by Name, Type, or Size

- **What it does:** Searches the filesystem for files or directories matching specific criteria.
- **Why we use it:** Locates lost configuration files or large log files across deep directory trees.
- **When to use it:** When you don't know the exact path of a file, or want to clean up `.log` files older than 7 days.

```bash
# Search for all .log files across the entire system
find / -name "*.log" 2>/dev/null

# Find files larger than 100MB
find /var/log -type f -size +100M
```
