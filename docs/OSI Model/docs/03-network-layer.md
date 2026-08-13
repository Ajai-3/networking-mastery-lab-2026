# Layer 3: Network Layer

The **Network Layer** handles finding the best path for data to travel across different networks around the world. Once Layer 4 breaks your data into smaller chunks, Layer 3 wraps each chunk into a **Packet** and attaches IP addresses so routers know where to send it.

---

## What It Actually Does

1. **Logical Addressing (IP Addresses)**: Attaches the source IP address (your device) and the destination IP address (the web server) to every packet using IPv4 or IPv6.
2. **Routing & Path Determination**: Determines the fastest and most efficient path through thousands of interconnected routers on the internet. It is the method of moving the data packet from source to destination.
3. **Packetizing**: Wraps the Layer 4 segment into a standardized Layer 3 package called a **Packet**.
   * To form an IP packet, the Network Layer attaches the sender and receiver IP addresses onto the segment packet to ensure that packets reach properly.

---

## Common Routing Protocols at Layer 3

* **OSPF** (Open Shortest Path First)
* **BGP** (Border Gateway Protocol)
* **IS-IS** (Intermediate System to Intermediate System)

---

## Real-Life Example: A GPS Navigation App

Imagine mailing a package from New York to London:
* **IP Address**: Acts like the mailing address (Country, City, Street, Zip Code).
* **Routers**: Act like intersections and highway signs. When a packet reaches a router, the router reads the destination IP address and decides: *"Send this packet down Highway A because Highway B has heavy traffic."*

---

## Main Protocols & Devices at Layer 3

* **IP (Internet Protocol)**: IPv4 (e.g., `192.168.1.1`) and IPv6 handle the logical addressing system.
* **ICMP**: Handles error reporting and diagnostics (used by the `ping` command).
* **Routers**: Physical hardware or virtual devices that move packets between different networks.

---

## Key Takeaway for Beginners

Layer 3 acts as the GPS and Traffic Controller of the internet. It doesn't care what is inside the data—it only cares about reading the IP addresses and finding the best route to get the packet to its destination.
