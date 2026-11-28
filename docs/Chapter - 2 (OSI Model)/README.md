# Chapter 2: OSI Model (Open System Interconnection Model)

The **OSI Model (Open System Interconnection Model)** was introduced by the International Organization for Standardization (ISO) in 1984. It defines and explains how data is transferred from one computer to another across a computer network, enabling systems of different architectures (such as Microsoft Windows and macOS) to communicate seamlessly.

In its basic form, two computer end-points connected via LAN cables (Network Media), connectors (RJ45), and Network Interface Cards (NICs) form a network. The OSI Model standardizes this process into **7 distinct layers**, where each layer is a package of protocols (rules and conventions).

**Before initiating the request this 2 steps will happen**

1 - **DNS Resolution**: Translates the human-readable domain name (like example.com) into an IP address. If the domain name does not exist or fails to resolve, the client cannot find the destination address, making it impossible to send the request.

2 - **TCP Handshake (Connection Establishment)**: Performs a 3-way handshake (SYN $\rightarrow$ SYN-ACK $\rightarrow$ ACK) to establish a reliable connection between the client and server. This verifies that the server is online, reachable, and ready to receive data before any actual application traffic is transmitted.

Protocol Accuracy: Note that the TCP handshake applies specifically to TCP-based protocols (like HTTP/HTTPS). UDP-based communication skips this step because it is connectionless.

---

![alt.image](./image/osi.png)

## Covered Topics

- [**Layer 7: Application Layer**](docs/application-layer.md)
  - Network applications vs. Application Layer protocols
  - Basis for network services: FTP (File transfer), HTTP/HTTPS (Web surfing), SMTP (Emails), TELNET (Virtual terminals)
  - Provides direct services for user network activities

- [**Layer 6: Presentation Layer**](docs/presentation-layer.md)
  - Translation: Converting character/number data to binary format (e.g., ASCII to EBCDIC)
  - Data Compression: Bit reduction (Lossy/Lossless) for faster transmission in streaming
  - Encryption & Decryption: Security and data integrity using SSL protocol

- [**Layer 5: Session Layer**](docs/session-layer.md)
  - Connection Setup, Management, and Termination: Establishes, maintains, and terminates communication sessions using session services such as NetBIOS.
  - Session Establishment: Starts a communication session between two applications.
  - Session Management: Maintains active communication sessions between applications.
  - Synchronization and Checkpoints: Adds checkpoints during communication to help resume from the last checkpoint if an interruption occurs.

- [**Layer 4: Transport Layer**](docs/transport-layer.md)
  - Segmentation: Sequence numbers and port numbers for routing to correct applications
  - Flow Control: Adjusting transmission rates (e.g., 50 Mbps down to 10 Mbps) to match receiver capacity
  - Error Control: Checksum bit checks and ARQ retransmission schemes
  - Connection-Oriented (TCP) vs. Connectionless (UDP) services

- [**Layer 3: Network Layer**](docs/network-layer.md)
  - Logical Addressing: Assigning sender & receiver IP addresses (IPv4 / IPv6) to data packets
  - Routing: Moving packets across different networks using subnet masks (e.g., `255.255.255.0`)
  - Path Determination: Selecting optimal delivery paths using protocols like OSPF, BGP, and IS-IS

- [**Layer 2: Data Link Layer**](docs/data-link-layer.md)
  - Physical Addressing: Assigning manufacturer MAC addresses to data frames
  - Framing: Software embedded in NIC encapsulating IP packets for local media (Ethernet, Satellite, Wireless)
  - Media Access Control: CSMA (Carrier Sense Multiple Access) to avoid data collisions
  - Error Detection: Using bits in frame tails to detect media transmission errors

- [**Layer 1: Physical Layer**](docs/physical-layer.md)
  - Converting binary bitstreams (0s and 1s) into physical signals
  - Media-dependent signal generation: Electrical signals (Copper/LAN cable), Light signals (Optical Fiber), Radio signals (Air)
  - End-to-end signal reception and frame conversion for upper layer processing