# Viewing & Editing Files

## Covered Topics

- [Quick-Start (The 3 Ws)](#quick-start-the-3-ws)
- [cat — Concatenate & Print Short Files](#cat--concatenate--print-short-files)
- [less & more — Paginated File Inspection](#less--more--paginated-file-inspection)
- [head & tail — View First / Last Lines (tail -f live logs)](#head--tail--view-first--last-lines-tail--f-live-logs)
- [nano & vim — Terminal Text Editors](#nano--vim--terminal-text-editors)
- [grep — Search Pattern Inside Files](#grep--search-pattern-inside-files)

---

## Quick-Start (The 3 Ws)

- **What is it?** Essential CLI utilities used to read, inspect, search, and edit text files and system logs on Linux.
- **Why do we use it?** Log analysis and configuration editing represent a massive portion of daily DevOps troubleshooting.
- **When do we use it?** Debugging application errors, editing Nginx/Docker configs, or monitoring live production logs.

---

## cat — Concatenate & Print Short Files

- **What it does:** Prints the entire contents of a file directly to the terminal screen.
- **Why we use it:** Fast, non-interactive viewing of small configuration files, environment variables, or short scripts.
- **When to use it:** Inspecting small files (`cat /etc/resolv.conf` or `cat .env`). *Avoid using `cat` on multi-gigabyte log files as it floods your terminal!*

```bash
cat /etc/hostname
```

---

## less & more — Paginated File Inspection

- **What it does:** Opens files in a scrollable, paginated view without loading the whole file into memory at once.
- **Why we use it:** Allows reading large log files page-by-page (Press `Space` to page down, `b` to page up, `/search` to search, `q` to quit).
- **When to use it:** Safely inspecting large system or application log files (`/var/log/syslog`).

```bash
less /var/log/nginx/access.log
```

---

## head & tail — View First / Last Lines (tail -f live logs)

- **What it does:** `head` shows the top N lines; `tail` shows the bottom N lines.
- **Why we use it:** `tail -f` (follow mode) is **one of the most critical DevOps commands** — it streams new log lines live as they are written to disk.
- **When to use it:** 
  - `head -n 20 app.log`: Inspecting file headers or initial output.
  - `tail -f /var/log/nginx/error.log`: Watching live incoming web traffic errors in real-time during a deployment.

```bash
# View last 50 lines of log file
tail -n 50 /var/log/app.log

# Stream live log output in real-time (Press Ctrl+C to exit)
tail -f /var/log/nginx/error.log
```

---

## nano & vim — Terminal Text Editors

- **What it does:** In-terminal text editors used to edit files directly over SSH.
- **Why we use it:** Servers usually lack a graphical user interface (GUI), requiring text file edits via terminal.
- **When to use it:** Modifying server config files (`/etc/nginx/nginx.conf`, `/etc/fstab`, or Docker files).

### Vim Survival Guide (Essential Commands):
- Press `i` to enter **Insert Mode** (start typing/editing).
- Press `Esc` to return to **Command Mode**.
- Type `:w` and hit Enter to **Save**.
- Type `:q` and hit Enter to **Quit**.
- Type `:wq` and hit Enter to **Save & Quit**.
- Type `:q!` and hit Enter to **Force Quit without saving**.

```bash
# Edit file with nano (easier for absolute beginners)
nano /etc/hosts

# Edit file with Vim (standard on almost all production servers)
vim /etc/nginx/nginx.conf
```

---

## grep — Search Pattern Inside Files

- **What it does:** Searches for specific text strings or regex patterns inside files and prints matching lines.
- **Why we use it:** Instantly filters out noise from massive log files to isolate specific errors or user requests.
- **When to use it:** Hunting for error strings across logs (`grep "500 Internal Server Error" access.log`).

```bash
# Case-insensitive search (-i) with line numbers (-n)
grep -in "error" /var/log/syslog

# Search recursively (-r) through all files in a directory
grep -rn "DB_PASSWORD" /var/www/app/

# Combine with tail using pipe (|)
tail -f /var/log/nginx/error.log | grep "404"
```
