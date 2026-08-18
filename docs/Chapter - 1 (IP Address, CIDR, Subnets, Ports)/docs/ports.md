# Network Ports Guide (DevOps & Networking)

## What is a Network Port?

A **Port** is a logical communication endpoint at Layer 4 (Transport Layer) of the OSI model. While an **IP address** identifies the server/machine on a network, the **Port number** identifies the specific service or application running on that machine.

---

## Port Number Ranges

Port numbers range from **0 to 65535** and are categorized into three main ranges by IANA:

| Category | Range | Description |
| :--- | :--- | :--- |
| **Well-Known Ports** | `0` – `1023` | Reserved for system protocols and core services (SSH, HTTP, HTTPS, DNS, DHCP). Require root/admin privileges to bind. |
| **Registered Ports** | `1024` – `49151` | Used for user apps, databases, and custom frameworks (MySQL, Postgres, Redis, MongoDB, Jenkins). |
| **Dynamic / Ephemeral Ports** | `49152` – `65535` | Short-lived client ports allocated dynamically by OS when initiating outbound requests. |

---

## Essential DevOps & Sysadmin Ports Reference

| Port | Protocol | Service | Description / Use Case |
| :--- | :--- | :--- | :--- |
| **20 / 21** | TCP | **FTP** | File Transfer Protocol (data/control) |
| **22** | TCP | **SSH / SFTP** | Secure Shell remote login & file transfer |
| **23** | TCP | **Telnet** | Unencrypted remote text interface (Legacy) |
| **25** | TCP | **SMTP** | Simple Mail Transfer Protocol (email sending) |
| **53** | TCP/UDP | **DNS** | Domain Name System name resolution |
| **67 / 68** | UDP | **DHCP** | Dynamic Host Configuration Protocol |
| **80** | TCP | **HTTP** | Unencrypted Web Traffic |
| **123** | UDP | **NTP** | Network Time Protocol (clock sync) |
| **161 / 162**| UDP | **SNMP** | Simple Network Management Protocol |
| **389** | TCP | **LDAP** | Lightweight Directory Access Protocol |
| **443** | TCP | **HTTPS** | Encrypted TLS/SSL Web Traffic |
| **636** | TCP | **LDAPS** | Secure LDAP over TLS |
| **1433** | TCP | **MSSQL** | Microsoft SQL Server Database |
| **1521** | TCP | **Oracle DB**| Oracle Database Listener |
| **3000** | TCP | **Node.js / Grafana** | Common web application / dashboard port |
| **3306** | TCP | **MySQL / MariaDB** | MySQL Relational Database Server |
| **3389** | TCP | **RDP** | Remote Desktop Protocol (Windows GUI) |
| **5432** | TCP | **PostgreSQL**| PostgreSQL Database Server |
| **6379** | TCP | **Redis** | In-memory key-value cache/store |
| **8080** | TCP | **HTTP Alt / Tomcat / Jenkins** | Common web application alternative port |
| **9090** | TCP | **Prometheus**| Prometheus Monitoring Server |
| **27017** | TCP | **MongoDB** | NoSQL Document Database |

---

## TCP vs. UDP Ports

* **TCP (Transmission Control Protocol)**: Connection-oriented, reliable, guarantees order and packet delivery via 3-way handshake. (e.g., SSH:22, HTTP:80, HTTPS:443).
* **UDP (User Datagram Protocol)**: Connectionless, stateless, faster with lower overhead. Does not guarantee order or delivery. (e.g., DNS:53, NTP:123, Video Streaming, VoIP).

---

## How Ports Work in Practice (IP + Port Socket)

A communication channel is established via a **Socket Pair**:

$$\text{Source IP : Source Port} \longleftrightarrow \text{Destination IP : Destination Port}$$

### Example: Web Request to `https://example.com`
* **Client (Your Machine)**: `192.168.1.50 : 54321` (Ephemeral Port)
* **Server**: `93.184.216.34 : 443` (Standard HTTPS Port)

---

## Troubleshooting Commands for DevOps

### Check Listening Ports on Linux
```bash
# Using ss (modern replacement for netstat)
ss -tulpn

# Using lsof (list open files / sockets)
lsof -i :8080
```

### Test Remote Port Accessibility
```bash
# Test TCP connection to host on specific port
nc -zv 10.0.1.50 22

# Test with telnet
telnet 10.0.1.50 443
```
