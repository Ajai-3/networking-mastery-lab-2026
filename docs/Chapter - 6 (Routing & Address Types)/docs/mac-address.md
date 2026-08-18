# MAC Address & Layer 2 Addressing

## Covered Topics

- [What is a MAC Address?](#what-is-a-mac-address)
- [Layer 2 vs. Layer 3 Addressing (MAC vs. IP)](#layer-2-vs-layer-3-addressing-mac-vs-ip)
- [MAC Address Structure & Format](#mac-address-structure--format)
- [ARP (Address Resolution Protocol) — Mapping IP to MAC](#arp-address-resolution-protocol--mapping-ip-to-mac)

---

## What is a MAC Address?

A **MAC (Media Access Control) Address** is a permanent, hardware-level unique identifier burned directly into a device's **Network Interface Card (NIC)** during manufacturing (Ethernet card, Wi-Fi chip).

Operates at **Layer 2 (Data Link Layer)** of the OSI model.

---

## Layer 2 vs. Layer 3 Addressing (MAC vs. IP)

Understanding the distinction between MAC and IP addresses is a fundamental networking concept:

| Attribute | MAC Address | IP Address |
| :--- | :--- | :--- |
| **OSI Layer** | **Layer 2 (Data Link)** | **Layer 3 (Network)** |
| **Address Type** | Physical / Hardware Address | Logical / Network Address |
| **Flexibility** | Generally fixed per physical hardware | Dynamic (Changes based on network attachment) |
| **Purpose** | Identifies **which physical device** it is | Identifies **where the device is located** on a network |
| **Scope** | Local Area Network (LAN) frame delivery only | Global / Inter-network routing |

> **Analogy:** 
> - **MAC Address** $\rightarrow$ Your passport number or fingerprint (identifies your physical identity permanently).
> - **IP Address** $\rightarrow$ Your current mailing address (changes whenever you move to a new apartment or network).

---

## MAC Address Structure & Format

A MAC address is a **48-bit (6-byte)** hexadecimal value typically written as six pairs of characters separated by colons or hyphens:

$$\text{Format: } \texttt{00:1A:2B:3C:4D:5E}$$

```
 ┌───────────────────────────┬───────────────────────────┐
 │ Organizationally Unique   │ Network Interface         │
 │ Identifier (OUI)          │ Controller (NIC) Specific │
 ├───────────────────────────┼───────────────────────────┤
 │         00:1A:2B          │         3C:4D:5E          │
 └───────────────────────────┴───────────────────────────┘
```
- **First 3 Bytes (OUI):** Identifies the hardware vendor (e.g., Apple, Cisco, Intel, Realtek).
- **Last 3 Bytes:** Unique serial identifier assigned by the manufacturer.

---

## ARP (Address Resolution Protocol) — Mapping IP to MAC

On a local network (LAN), routers and switches cannot send raw physical frames using IP addresses alone. 

**ARP (Address Resolution Protocol)** bridges Layer 3 and Layer 2 by translating a known **IP address** into its matching physical **MAC address**:

```
Host A asks local network: "Who has IP 192.168.1.50? Tell 192.168.1.10"
Host B replies:             "192.168.1.50 is at MAC 00:1A:2B:3C:4D:5E"
```
Once ARP resolves the MAC address, data frames can be transmitted directly across local Ethernet switches.