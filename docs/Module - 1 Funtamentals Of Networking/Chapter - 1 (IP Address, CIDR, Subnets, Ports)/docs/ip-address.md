# IP Address Guide (DevOps & Networking)

## What is an IP Address?

An **IP (Internet Protocol) Address** is a unique numerical label assigned to every device connected to a computer network that uses the Internet Protocol for communication. It acts like a digital postal address, allowing devices to locate and send data to one another.

---

## Key Functions of an IP Address

1. **Host or Network Identification**: Uniquely identifies a device on a local network or the global internet.
2. **Location Addressing**: Specifies the path for routing data packets from source to destination across multiple network hops.

---

## IPv4 vs. IPv6 Comparison

| Feature | IPv4 | IPv6 |
| :--- | :--- | :--- |
| **Address Length** | 32 bits (4 bytes) | 128 bits (16 bytes) |
| **Format** | Decimal notation (e.g., `192.168.1.1`) | Hexadecimal notation (e.g., `2001:0db8:85a3::8a2e:0370:7334`) |
| **Total Addresses** | ~4.3 Billion ($2^{32}$) | ~340 Undecillion ($2^{128}$) |
| **Header Size** | Variable (20–60 bytes) | Fixed (40 bytes) |
| **Configuration** | Manual or DHCP | Auto-configuration (SLAAC) or DHCPv6 |

---

## IPv4 Structure Deep Dive

An IPv4 address consists of **32 binary bits**, divided into **4 octets** (8 bits each) separated by dots.

![IPv4 Address Structure](../image/ipv4.png)

### Example Conversion
* **Dotted Decimal**: `192.168.1.1`
* **Binary Representation**: `11000000.10101000.00000001.00000001`

---

## Public vs. Private IP Addresses

### 1. Private IP Addresses
Used inside local area networks (LANs), home networks, and corporate virtual private clouds (VPCs). Private IPs are **non-routable** over the public internet.

**RFC 1918 Private Ranges:**
* **Class A**: `10.0.0.0` – `10.255.255.255` (`10.0.0.0/8`)
* **Class B**: `172.16.0.0` – `172.31.255.255` (`172.16.0.0/12`)
* **Class C**: `192.168.0.0` – `192.168.255.255` (`192.168.0.0/16`)

### 2. Public IP Addresses
Globally unique IP addresses assigned by ISPs and managed by IANA/RIRs. Public IPs are **routable** over the global internet.

---

## Static vs. Dynamic IP Addresses

* **Static IP**: Permanently assigned to a device (e.g., database servers, API gateways, production ingress controllers). Does not change on reboot.
* **Dynamic IP**: Temporarily leased to a device via **DHCP** (Dynamic Host Configuration Protocol). Commonly used for user devices and ephemeral cloud nodes.

---

## Cloud & DevOps Considerations

* **AWS Elastic IP (EIP)**: A static IPv4 address designed for dynamic cloud computing. You can associate an EIP with any EC2 instance to keep public endpoints persistent.
* **NAT Gateway**: Translates private IP addresses of instances in a private subnet to a single public IP to allow outbound internet access without exposing servers inbound.
* **Dual-Stack**: Configuring cloud resources to support both IPv4 and IPv6 simultaneously for legacy compatibility and modern scale.
