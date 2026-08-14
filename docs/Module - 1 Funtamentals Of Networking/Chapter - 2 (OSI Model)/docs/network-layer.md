# Layer 3: Network Layer

## Overview

The Network Layer handles the transmission of data segments across different networks, moving them from a source computer to a destination computer across network boundaries.

* **Data Unit:** Data units at the Network Layer are called **Packets**.
* **Device:** **Routers** reside and operate at this layer.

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
