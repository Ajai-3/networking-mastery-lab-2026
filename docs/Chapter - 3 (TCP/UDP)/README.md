# Chapter 3: Transport Layer Protocols (TCP/UDP)

Welcome to Chapter 3 of the Networking Mastery Lab. This chapter covers **Layer 4 (Transport Layer)** protocols and mechanics essential for understanding host-to-host communication, application process multiplexing, stateful vs. stateless traffic flow, network reliability, and latency trade-offs in cloud infrastructure and software architecture.

---

## Covered Topics

- [**TCP (Transmission Control Protocol)**](docs/tcp.md)
  - Connection-oriented architecture and the 3-way handshake
  - Guaranteed delivery mechanics (zero packet loss, sequence ordering, integrity checksums)
  - Receiver-driven **Flow Control** using the sliding window mechanism
  - Network-aware **Congestion Control** (Slow start, congestion probing, rate throttling)
  - Connection termination sequence (4-way teardown) and speed vs. reliability trade-offs

- [**UDP (User Datagram Protocol)**](docs/udp.md)
  - Connectionless "fire-and-forget" data transmission model
  - Best-effort delivery characteristics (no ACKs, no retransmissions, no ordering)
  - Real-time application use cases (Video/audio streaming, online gaming, DNS, VoIP)
  - Lightweight 8-byte header structure vs. TCP's 20–60 byte header overhead

- [**TCP vs. UDP Comparison**](docs/tcp-vs-udp.md)
  - Architectural trade-offs: Guaranteed accuracy vs. minimal latency
  - Protocol header structural comparison and byte-overhead breakdown
  - Comprehensive feature comparison matrix across 12 protocol parameters
  - Real-world decision framework for backend engineering and network architecture

- [**3-Way Handshake & Connection Lifecycle**](docs/three-way-handshake.md)
  - Initial Sequence Number (ISN) synchronization and ACK tracking math
  - TCP state transition model (`CLOSED`, `LISTEN`, `SYN-SENT`, `SYN-RCVD`, `ESTABLISHED`)
  - Connection termination sequence (`FIN` / `ACK`) and `TIME_WAIT` state mechanics
  - Security deep dive: SYN Flood DDoS attacks, SYN Cookies defense, and `RST` resets

- [**Port Numbers & Sockets**](docs/ports-and-sockets.md)
  - Process identification & 4-tuple socket pairs (`Source IP:Port` ↔ `Dest IP:Port`)
  - Port range classifications: Well-Known (0–1023), Registered (1024–49151), Ephemeral (49152–65535)
  - Essential DevOps service port mapping (HTTP 80, HTTPS 443, SSH 22, DNS 53, Databases)
  - How operating systems multiplex outbound client connections to specific browser tabs
