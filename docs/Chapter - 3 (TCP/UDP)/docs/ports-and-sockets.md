
# Port Numbers & Sockets

## Covered Topics 

- [What is a Port Number?](#what-is-a-port-number)
- [Port Classifications & Ranges](#port-classifications--ranges)
- [What is a Socket?](#what-is-a-socket)
- [Key Interview Takeaway](#key-interview-takeaway)

---

## What is a Port Number?

A port is a number (**0–65535**) that identifies a specific application or process running on a device. Your device has one IP address but runs many things at once — an IP address alone can't tell the operating system which application incoming data belongs to. The port number solves that.

An IP address gets data to the correct device on a network, but a **port number** directs that data to the specific application or process running on that device. Think of an IP address like a building's street address, and the port number like the specific apartment number inside that building.

---

## Port Classifications & Ranges

Port numbers are 16-bit integers ranging from **0 to 65535**, split into three official categories:

### 1. Well-Known Ports (0 – 1023)
Reserved for standard, widely used services and core system processes. These are the ones worth memorizing cold:
- **20 / 21** → FTP (File Transfer Protocol)
- **22** → SSH (Secure Shell)
- **23** → Telnet
- **25** → SMTP (Simple Mail Transfer Protocol)
- **53** → DNS (Domain Name System)
- **80** → HTTP (Hypertext Transfer Protocol)
- **443** → HTTPS (HTTP Secure)

### 2. Registered Ports (1024 – 49151)
Used by specific applications, frameworks, and databases (not OS-reserved, but commonly assigned to known software). Less critical to memorize:
- **3306** → MySQL
- **5432** → PostgreSQL
- **6379** → Redis
- **27017** → MongoDB

### 3. Dynamic / Ephemeral Ports (49152 – 65535)
Short-lived, temporary ports. Your device picks these automatically for outgoing connections — you never manually assign them.

---

## What is a Socket?

A **socket** is the combination of an **IP Address + Port Number** (e.g., `192.168.1.50:443`). Every active TCP connection is uniquely identified by a **socket pair**:

- **Source IP & Source Port** (Client)
- **Destination IP & Destination Port** (Server)

---

## Key Interview Takeaway

> When your web browser opens a site, your OS picks a random **ephemeral source port** (e.g., `51234`) to connect to the server's **destination port** (`443`). This socket pair (`client_ip:51234` ↔ `server_ip:443`) ensures that response packets return to the exact browser tab that sent the request.


