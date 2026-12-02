# Layer 4: Transport Layer

## Overview

The Transport Layer controls the reliability of communication between end hosts. Data received from the Session Layer is processed here before being handed down to the Network Layer.

* **Data Unit:**
  * **TCP** → Data is called a **Segment**.
  * **UDP** → Data is called a **Datagram**.

---

## Core Functions

### 1. Segmentation
* Data received from the Session Layer is divided into smaller data units called **segments**.
* Each segment has two main parts — a **Header** (control information) and **Data** (the actual application message content):
  * **Source & Destination Port Numbers:** Directs the segment to the correct application process.
  * **Sequence & Acknowledgment Numbers:** Enables the receiver to reassemble smaller segments back into the correct original order and confirm delivery.
  * **Checksum & Other Control Information:** Verifies data integrity and manages flow/error control.

![One Transport Layer Segment](../image/transport-segment.png)

#### Source & Destination Ports in a Segment
> **Remember:** An **IP address** identifies the device; a **port** identifies the application endpoint. Ephemeral ports are dynamically assigned from a higher port-number range by the operating system.

* **Outbound Request (e.g., Chrome loading an HTTPS site):**
  * **Source port (`50000`):** Temporary port assigned by your OS to Chrome.
  * **Destination port (`443`):** Port where the server's HTTPS service listens.
* **When the response comes back:**
  * **Source port:** `443`
  * **Destination port:** `50000`

**Port Ranges:**

| Range | Purpose | Meaning |
| :--- | :--- | :--- |
| `0–1023` | **Well-known ports** (HTTPS `443`, HTTP `80`) | Standard, commonly known services (HTTP, HTTPS, SSH) |
| `1024–49151` | **Registered ports** | Applications running their own services (Node.js, MySQL) |
| `49152–65535` | **Dynamic/Private (ephemeral) ports** | Temporary ports assigned to clients (Chrome, Firefox) |

### 2. Flow Control
* Controls the amount of data transmitted to match the rate at which the receiver can process data, preventing loss or underutilization.
* **Example Scenario:**
  * Server max transmission rate = 100 Mbps; Mobile max processing rate = 10 Mbps.
  * If server sends data at 50 Mbps, the mobile phone (via Transport Layer) requests the server to slow down transmission to 10 Mbps to prevent packet loss.
  * If server sends data at 5 Mbps, the mobile phone requests the server to increase transmission to 10 Mbps to maintain optimal system performance.

### 3. Error Control
* Protects against lost or corrupted data segments.
* Uses **Checksum** (a group of 1s and 0s added to each segment) to identify corrupted data units upon arrival.
* Uses **Automatic Repeat Request (ARQ)** schemes to retransmit lost or erroneous data.

---

## Services & Protocols

The Transport Layer offers two types of transmission services:

| Protocol | Data Unit | Service Type | Characteristics | Applications / Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **TCP** (Transmission Control Protocol) | **Segment** | Connection-Oriented | Requires feedback; guarantees delivery; retransmits lost packets | World Wide Web (HTTP/S), Email (SMTP), File Transfer (FTP) |
| **UDP** (User Datagram Protocol) | **Datagram** | Connectionless | Faster; no feedback requirement; does not retransmit lost packets | Streaming audio/video, Online gaming, VoIP, TFTP, DNS |

---

## Summary

The Transport Layer manages **Segmentation**, **Flow Control**, **Error Control**, and provides **Connection-Oriented (TCP)** and **Connectionless (UDP)** transmission services.
