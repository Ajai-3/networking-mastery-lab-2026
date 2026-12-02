# Layer 2: Data Link Layer

## Overview

The Data Link Layer receives IP packets from the Network Layer and encapsulates them into frames for transmission over a local network link.

The type of frame depends on the technology being used:

- **Ethernet:** Uses Ethernet II frames (IEEE 802.3).
- **Wi-Fi:** Uses Wi-Fi frames (IEEE 802.11).
- **Mobile Data (4G/5G):** Uses cellular radio frames following LTE/5G protocols.

**Data Unit:** Frame.

---

## Addressing

### 1. Source MAC Address
The MAC address of the sending network interface.

Example: Your laptop's Wi-Fi MAC address.

### 2. Destination MAC Address
The MAC address of the next-hop device on the local network link.

Example: If your laptop sends a request to Google through your home router:
- Source MAC = Laptop's Wi-Fi MAC.
- Destination MAC = Router's Wi-Fi MAC.

**Important:** The destination MAC is normally the next-hop router's MAC when the destination IP is outside your local network. It is not Google's MAC address.

### 3. IP Address vs MAC Address

- **Source IP:** Identifies the original sender.
- **Destination IP:** Identifies the final destination (Google).
- **Source MAC:** Identifies the sender on the current link.
- **Destination MAC:** Identifies the next-hop receiver on the current link.

---

## Core Functions

### 1. Framing and Encapsulation

The Data Link Layer adds a header and trailer to the IP packet to create a frame.

**Ethernet Frame Structure:**

![Ethernet Frame Structure](../image/ethernet-frame.png)

| Field | Purpose |
|---|---|
| Destination MAC | MAC address of the next-hop device |
| Source MAC | MAC address of the sending interface |
| Type | Identifies the encapsulated protocol (IPv4, IPv6, etc.) |
| Data | Contains the IP packet |
| FCS | Frame Check Sequence for error detection |

**FCS (Frame Check Sequence):**
- Located in the Ethernet frame trailer.
- Uses a 32-bit CRC value.
- Detects corruption during transmission.
- A frame with an invalid FCS is normally discarded.

### 2. MAC Address Resolution (ARP)

When sending an IPv4 packet over an Ethernet/Wi-Fi LAN, the device needs the next-hop MAC address.

**Example: Laptop sending a request to Google**

1. Laptop checks its routing table.
2. It finds that Google is outside the local network.
3. It selects the default gateway (Wi-Fi router).
4. Laptop checks its ARP cache for the router's MAC address.
5. If the MAC address is missing, it broadcasts an ARP Request on the local network.
6. Router responds with its MAC address.
7. Laptop uses that MAC as the destination MAC in its outgoing frame.

**Important:** ARP finds the router's MAC address, NOT Google's MAC address.

### 3. MAC Addresses Change at Every Hop

When a packet travels through multiple routers, each router removes the incoming Layer 2 frame and creates a new Layer 2 frame for the next link.

**Example: Laptop → R1 → R2 → R3 → Google**

| Hop | Source MAC | Destination MAC |
|---|---|---|
| Laptop → R1 | Laptop MAC | R1 MAC |
| R1 → R2 | R1 outgoing MAC | R2 MAC |
| R2 → R3 | R2 outgoing MAC | R3 MAC |
| R3 → Next Hop | R3 outgoing MAC | Next-hop MAC |

At every router:

1. Receives the incoming frame.
2. Removes the old Layer 2 header and trailer.
3. Checks the destination IP address.
4. Checks its routing table to select the next hop.
5. Creates a new frame with new source and destination MAC addresses.
6. Sends the new frame to the next hop.

**Important:**
- MAC addresses change at every link/hop.
- The destination IP normally remains the same throughout the journey.
- Each router only needs to know the MAC address of its own next hop.
- The laptop does not need to know all the MAC addresses along the route.

### 4. Mobile Data (4G/5G) Framing

Mobile data also uses Layer 2 framing, but it does not use ordinary Ethernet or Wi-Fi frames on the cellular radio link.

**Example: Phone accessing Google using mobile data**

1. Phone creates an IP packet containing Google's destination IP.
2. Cellular modem encapsulates the packet using cellular protocol layers such as PDCP, RLC and MAC.
3. Cellular radio frames are transmitted to the cell tower.
4. Cell tower receives and processes the cellular frames.
5. Mobile operator's network forwards the IP packet towards the Internet.
6. The packet eventually reaches Google's network.

**Important differences:**

| Feature | Ethernet | Wi-Fi | Mobile Data |
|---|---|---|---|
| Frame type | Ethernet frame | Wi-Fi frame | Cellular radio frames |
| Source MAC | Yes | Yes | No ordinary Ethernet-style MAC |
| Destination MAC | Yes | Yes | No ordinary Ethernet-style MAC |
| ARP | Yes, for IPv4 | Yes, for IPv4 | No ARP on cellular radio link |
| IP packet | Yes | Yes | Yes |
| Framing protocol | Ethernet | IEEE 802.11 | LTE/5G protocols |

**Cellular MAC clarification:**

4G/5G DOES have a MAC layer. For example, LTE/5G uses MAC, RLC and PDCP protocol layers.

However, the cellular MAC layer is different from Ethernet/Wi-Fi MAC addressing.

- The phone creates cellular radio frames.
- It does not add an ordinary Ethernet source MAC address.
- It does not add an ordinary Ethernet destination MAC address.
- It does not ARP to discover the cell tower's MAC address.
- Cellular networks use their own radio identifiers, scheduling and addressing mechanisms.

---

## 5. Media Access Control & Error Detection

**Media Access Control:**
Controls how devices share and access the communication medium.

**CSMA (Carrier Sense Multiple Access):**
- Checks whether the shared medium is available before transmitting.
- Used in traditional shared Ethernet and Wi-Fi mechanisms.
- Helps avoid collisions.

**Cellular Media Access:**
- 4G/5G uses network-controlled radio scheduling.
- The base station allocates radio resources to devices.
- It does not use ordinary Wi-Fi/Ethernet CSMA as its access mechanism.

**Error Detection:**
- Ethernet uses FCS (32-bit CRC) in its frame trailer.
- Wi-Fi uses its own FCS mechanism.
- Cellular protocols use their own error-detection mechanisms, including CRC checks at relevant protocol layers.

---

## Summary

The Data Link Layer provides:

1. **Framing:** Encapsulates IP packets into link-specific frames.
2. **Physical/Link Addressing:** Uses source and destination MAC addresses in Ethernet and Wi-Fi.
3. **ARP:** Resolves IPv4 addresses into MAC addresses on Ethernet/Wi-Fi LANs.
4. **Hop-by-Hop Delivery:** Each router removes the old frame and creates a new frame with new MAC addresses for the next link.
5. **FCS:** Detects frame corruption.
6. **Media Access Control:** Controls access to shared communication media.

**Remember:**

- IP addresses identify the source and final destination.
- MAC addresses identify the sender and next-hop receiver on an Ethernet/Wi-Fi link.
- MAC addresses change at every Ethernet/Wi-Fi hop.
- Mobile data uses cellular radio frames, not ordinary Ethernet/Wi-Fi MAC addresses.
- Every link uses framing appropriate to its underlying technology.