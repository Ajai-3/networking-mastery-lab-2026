# Layer 2: Data Link Layer

## Overview

The Data Link Layer receives data packets from the Network Layer and prepares them for transmission over physical local media.

Converts the packet received from the Network Layer into frames.

Whether you are connected via Ethernet or Wi-Fi, the Layer 3 IP Packet is still wrapped inside a Layer 2 Frame. The only difference is the type of Frame used for the physical medium:

Ethernet Cable (Wired): Uses an Ethernet II Frame (IEEE 802.3).

Wi-Fi (Wireless): Uses a Wi-Fi Frame (IEEE 802.11).

* **Data Unit:** Data units at the Data Link Layer are called **Frames**.
* **Implementation:** Embedded as software within the Network Interface Card (**NIC**) of a computer.
* **Local Media:** Refers to physical link media connecting computers/networks—such as Copper wire, Optical fiber, or Air (for radio signals)—not multimedia content (audio/video).

---

## Addressing Comparison

* **Logical Addressing (Layer 3):** IP addresses assigned at the Network Layer to identify sender and receiver across networks.
* **Physical Addressing (Layer 2):** MAC (Media Access Control) addresses assigned at the Data Link Layer to identify physical network interfaces on the local media.
  * **MAC Address:** A unique 12-digit alphanumeric hardware address embedded into the NIC by the manufacturer.

---

## Core Functions

The Data Link Layer performs two basic functions:

### 1. Media Access & Framing
Allows higher layers (Network, Transport, Application) to access local media by encapsulating IP packets into media-specific frames.

> **Framing & Encapsulation Walkthrough:**
> 1. **Desktop to Router R1 (Ethernet Cable):** Desktop NIC adds header and trailer to the IP packet to form an **Ethernet frame**.
> 2. **Router R1 to Router R2 (Satellite Link):** R1 de-capsulates the Ethernet frame back to an IP packet and re-encapsulates it into a **Satellite link frame**.
> 3. **Router R2 to Laptop (Wireless Link):** R2 de-capsulates the Satellite frame and re-encapsulates it into a **Wireless Data Link frame**.
> 4. **Laptop Reception:** Laptop receives the wireless frame, de-capsulates it, and forwards the IP packet up through Network Layer to Application Layer.

### 2. Media Access Control (MAC) & Error Detection

* **Media Access Control:** Regulates how data frames are placed onto and received from shared media when multiple devices are connected.
* **CSMA (Carrier Sense Multiple Access):** Monitors shared media to check if it is free before allowing a device to transmit, preventing data collisions between multiple transmitting hosts.
* **Error Detection:** The **tail/trailer** of each frame contains check bits used to detect errors caused by media transmission limitations.

---

## Summary

The Data Link Layer provides **Physical Addressing (MAC)**, **Framing**, **Media Access Control (CSMA)**, and **Error Detection** for local media transfers.
