# Permissions & Ownership

## Covered Topics

- [Quick-Start (The 3 Ws)](#quick-start-the-3-ws)
- [Linux File Permission Structure (rwx)](#linux-file-permission-structure-rwx)
- [chmod — Change File Permissions](#chmod--change-file-permissions)
- [chown — Change File Owner & Group](#chown--change-file-owner--group)
- [sudo — Execute Commands with Elevated Privileges](#sudo--execute-commands-with-elevated-privileges)

---

## Quick-Start (The 3 Ws)

- **What is it?** Security controls governing **who** (User, Group, Others) can **read, write, or execute** files on Linux.
- **Why do we use it?** Prevents unauthorized access, secures sensitive credentials, and ensures scripts have execution permission.
- **When do we use it?** When fixing `"Permission denied"` errors on bash scripts or securing SSH private keys (`chmod 400`).

---

## Linux File Permission Structure (rwx)

When running `ls -l`, permissions appear as 10 characters (e.g. `-rwxr-xr--`):

```
-   rwx   r-x   r--
│    │     │     └── Others (Read-only)
│    │     └──────── Group (Read + Execute)
│    └────────────── Owner/User (Read + Write + Execute)
└────────────────── File Type (- = File, d = Directory)
```

### Permission Values:
- **`r` (Read):** Value `4`
- **`w` (Write):** Value `2`
- **`x` (Execute):** Value `1`
- **Total `7` (`4+2+1`):** Full read, write, and execute access.

---

## chmod — Change File Permissions

- **What it does:** Modifies file or directory access permissions (Read, Write, Execute).
- **Why we use it:** Grant execution rights to scripts or restrict sensitive config permissions.
- **When to use it:** 
  - Making a new shell script executable: `chmod +x deploy.sh`.
  - Securing an SSH private key file (SSH requires private keys to be strictly read-only by owner): `chmod 400 ~/.ssh/id_rsa`.

```bash
# Make a script executable
chmod +x script.sh

# Set full permissions for Owner (7), Read+Exec for Group (5), None for Others (0)
chmod 750 deploy.sh

# Secure SSH key (Owner read-only)
chmod 400 id_rsa
```

---

## chown — Change File Owner & Group

- **What it does:** Changes the user owner and/or group owner of a file or directory.
- **Why we use it:** Files created by `root` (or build tools) must often be transferred to specific service users (e.g. `www-data`, `nginx`, `docker`).
- **When to use it:** When a web server gives `403 Forbidden` because Nginx doesn't own the website files.

```bash
# Change owner to www-data
sudo chown www-data /var/www/html/index.html

# Change owner AND group recursively (-R)
sudo chown -R www-data:www-data /var/www/html
```

---

## sudo — Execute Commands with Elevated Privileges

- **What it does:** Executes a single command with root (administrator) privileges.
- **Why we use it:** Linux best practice avoids logging in directly as `root`. `sudo` allows regular users to perform administrative tasks securely.
- **When to use it:** Installing software packages, editing system files in `/etc/`, restarting system services, or running port audits.

```bash
# Edit a system file requiring root access
sudo vim /etc/nginx/nginx.conf

# Restart a system service
sudo systemctl restart docker
```
