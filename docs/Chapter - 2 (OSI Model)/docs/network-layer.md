# Layer 3: Network Layer

## Overview

The Network Layer handles the transmission of data segments across different networks, moving them from a source computer to a destination computer across network boundaries.

* **Data Unit:** Data units at the Network Layer are called **Packets**.
* **Device:** **Routers** reside and operate at this layer.

---

## From Segment to IP Packet

When that data moves to the Network Layer:
1. The Network Layer adds an **IP header**.
2. The resulting unit is called an **IP packet**.

![Transport Segment to IP Packet](../image/ip-packet.png)

> **Remember:** Segment + IP header = IP packet.

The Network Layer adds both **source** and **destination** IP addresses:
* **Source IP:** Where the packet comes from.
* **Destination IP:** Where the packet needs to go.

### Simple Example: Source & Destination IP Addresses
Suppose your laptop (`192.168.1.50`) opens a website hosted on a web server (`93.184.216.34`):

* **Outbound Request (your laptop → web server):**
  * **Source IP:** `192.168.1.50` (your laptop — where the packet comes from)
  * **Destination IP:** `93.184.216.34` (the web server — where the packet needs to go)
* **Inbound Response (web server → your laptop):**
  * **Source IP:** `93.184.216.34` (the web server)
  * **Destination IP:** `192.168.1.50` (your laptop)

---

## Core Functions

The Network Layer performs three primary functions:

### 1. Logical Addressing
* Uses **IP Addressing** (IPv4 or IPv6) to uniquely identify devices across networks.
* Assigns both the **sender's IP address** and **receiver's IP address** to each data packet so that packets can reach their correct destination.

### 2. Routing
* The method of moving a data packet from source network to destination network based on logical IPv4/IPv6 address structures.
* **Example:**
  * Computer A (Network 1) communicates with Computer B (Network 2, such as devices connected to a home router).
  * The server includes the sender and receiver IP addresses in the packet headers.
  * Subnet masks (e.g., `255.255.255.0`) indicate which portion of the IP address represents the **network** (first 3 octets) and which portion represents the **host** (last octet).
  * Based on the IP format and mask, routers make routing decisions to forward packets to Network B and ultimately to Computer B.

### 3. Path Determination
* Evaluates all possible physical paths between the source and destination server/computer to select the optimal route for data delivery.
* **Layer 3 Protocols used for Path Determination:**
  * **OSPF** (Open Shortest Path First)
  * **BGP** (Border Gateway Protocol)
  * **IS-IS** (Intermediate System to Intermediate System)

---

## Summary

The Network Layer provides **Logical Addressing (IP)**, **Routing**, and **Path Determination** to transfer data packets between different networks using routers.
