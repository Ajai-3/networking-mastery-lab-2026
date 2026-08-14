# Layer 4: Transport Layer

## Overview

The Transport Layer controls the reliability of communication between end hosts. Data received from the Session Layer is processed here before being handed down to the Network Layer.

---

## Core Functions

### 1. Segmentation
* Data received from the Session Layer is divided into smaller data units called **segments**.
* Each segment contains:
  * **Source & Destination Port Numbers:** Directs the segment to the correct application process.
  * **Sequence Number:** Enables the receiver to reassemble smaller segments back into the correct original order.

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

| Protocol | Service Type | Characteristics | Applications / Use Cases |
| :--- | :--- | :--- | :--- |
| **TCP** (Transmission Control Protocol) | Connection-Oriented | Requires feedback; guarantees delivery; retransmits lost packets | World Wide Web (HTTP/S), Email (SMTP), File Transfer (FTP) |
| **UDP** (User Datagram Protocol) | Connectionless | Faster; no feedback requirement; does not retransmit lost packets | Streaming audio/video, Online gaming, VoIP, TFTP, DNS |

---

## Summary

The Transport Layer manages **Segmentation**, **Flow Control**, **Error Control**, and provides **Connection-Oriented (TCP)** and **Connectionless (UDP)** transmission services.
