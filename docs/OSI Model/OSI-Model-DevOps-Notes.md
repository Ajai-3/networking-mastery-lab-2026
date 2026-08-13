# Networking - DevOps

## What is the OSI Model?

The **OSI (Open Systems Interconnection) Model** is a 7-layer framework that explains how data travels through a network from one computer to another.

Click each layer below to view the detailed notes and real-life analogies for that specific layer:

* ### [Layer 7: Application Layer](./docs/07-application-layer.md)
  Connects apps to the network (e.g., your web browser, HTTP/HTTPS, SMTP, DNS, FTP).
* ### [Layer 6: Presentation Layer](./docs/06-presentation-layer.md)
  Formats, encrypts (TLS vs. SSL), and compresses data so both systems understand it safely.
* ### [Layer 5: Session Layer](./docs/05-session-layer.md)
  Starts, manages, and stops the communication connection between two devices.
* ### [Layer 4: Transport Layer](./docs/04-transport-layer.md)
  Breaks data into segments, assigns port numbers, and controls flow/error handling (TCP vs. UDP).
* ### [Layer 3: Network Layer](./docs/03-network-layer.md)
  Finds the best path across the internet using IP addresses and routing protocols (OSPF, BGP, IS-IS).
* ### [Layer 2: Data Link Layer](./docs/02-data-link-layer.md)
  Delivers data between devices on the same local network using MAC addresses and frames.
* ### [Layer 1: Physical Layer](./docs/01-physical-layer.md)
  Sends raw 0s and 1s over physical media (Wi-Fi radio waves, Ethernet copper, fiber optic).

---

## Summary of the Client Side Journey (Top to Bottom)

1. **Layer 7**: Formats the request (HTTP).
2. **Layer 6**: Encrypts it (TLS).
3. **Layer 5**: Tracks the session connection.
4. **Layer 4**: Cuts into pieces & adds Ports (TCP).
5. **Layer 3**: Adds target IP (Packet).
6. **Layer 2**: Adds local router MAC (Frame).
7. **Layer 1**: Converts to physical signals (Bits / Radio Waves) and sends it out into the world.

---

## What Actually Happens When You Send a Request (Real Technical Flow)

### Scenario: You type `https://www.example.com` and hit Enter.

1. **Layer 7 — Application**
   * Browser builds the HTTP request:
     ```http
     GET / HTTP/1.1
     Host: www.example.com
     ```
   * Includes headers, method (GET/POST), path, cookies, etc.

2. **Layer 6 — Presentation**
   * **Encoding**: Text data is converted to a standard format (usually UTF-8).
   * **Compression**: If enabled, data is compressed (Gzip) to reduce size.
   * **Encryption**: TLS encrypts the entire HTTP request so it becomes unreadable to anyone intercepting it.
   * *Output at this point*: encrypted, compressed byte stream — no longer readable HTTP text.

3. **Layer 5 — Session**
   * TCP connection (already opened during TLS handshake) is used to maintain this ongoing exchange.
   * Browser tracks which request belongs to which open connection (important when multiple requests happen for one page — HTML, CSS, images, etc.).

4. **Layer 4 — Transport (TCP)**
   * Encrypted data is broken into segments (each segment has a max size, ~1460 bytes typically, due to MTU limits).
   * TCP header added to each segment:
     * **Source port**: Random (e.g., `54321`)
     * **Destination port**: `443` (HTTPS)
     * **Sequence number** (so segments can be reordered correctly)
     * **Checksum** (error detection)

5. **Layer 3 — Network (IP)**
   * Each TCP segment is wrapped into an IP packet.
   * IP header added:
     * **Source IP**: Your device's IP
     * **Destination IP**: Server's IP
     * **TTL** (Time To Live — packet dies after too many hops, prevents infinite loops)

6. **Layer 2 — Data Link**
   * Each IP packet is wrapped into a frame.
   * Frame header added:
     * **Source MAC**: Your network card
     * **Destination MAC**: Your router's MAC (not the server's — this only covers the local network segment)
   * Frame also has a trailer with error-checking (CRC).

7. **Layer 1 — Physical**
   * Frame is converted into actual electrical signals (wired) or radio waves (Wi-Fi).
   * Transmitted out of your network card into the physical medium (cable/air).

---

> **Key Takeaway**: All 7 layers happen on the client side, in order, before anything leaves your device. Encapsulation (adding headers layer by layer) is a client-side process, top to bottom (7 -> 1).
> 
> Layer 1 sends the data to the next hop only. The proper destination is reached after multiple hops, where each intermediate router only processes up to Layer 3 (IP) to decide the next hop — not Layer 1.
