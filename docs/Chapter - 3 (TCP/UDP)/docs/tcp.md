# TCP - Transmission Control Protocol

## Covered Topics 

 - [What is TCP & Why Do We Need It?](#what-is-tcp--why-do-we-need-it)
 - [Guaranteed Delivery & Key Features](#guaranteed-delivery--key-features)
 - [Reliability Mechanics](#reliability-mechanics)
 - [Trade-off: Speed vs. Reliability](#trade-off-speed-vs-reliability)
 - [TCP Flow Control](#tcp-flow-control)
 - [Congestion Control — Protecting the Network](#congestion-control--protecting-the-network)
 - [How Connection Termination Works In TCP?](#how-connection-termination-works-in-tcp)
 - [Port Numbers & Sockets](#port-numbers--sockets)

## What is TCP & Why Do We Need It?

TCP stands for Transmission Control Protocol. Think of it like a phone call — before you say anything, you dial, the other person picks up, you both confirm you can hear each other, and only then do you start talking.

### The 3-Way Handshake
That "confirming before talking" part is called the **3-way handshake**. It happens before any actual data gets sent:

![TCP 3-Way Handshake](../image/3-way-handshake.png)

1. **SYN**: Your device sends a signal called SYN — basically *"I want to connect."*
2. **SYN-ACK**: The server replies SYN-ACK — *"okay, I'm ready, are you?"*
3. **ACK**: Your device sends ACK — *"yes, let's go."* Connection is now open.

> **Why does this matter?** Because TCP is **connection-oriented** — nothing gets sent until this handshake completes.

---

## Guaranteed Delivery & Key Features

TCP is used for guaranteed delivery:

- **Nothing gets lost:** If a piece goes missing, TCP resends it.
- **Right order:** It puts the pieces together in the correct sequence.
- **No errors:** It checks that the data isn't corrupted.

> **Use Case:** Use TCP when you need 100% accuracy, like loading web pages, emails, or downloading files.

---

## Reliability Mechanics

The second big idea: **TCP is reliable**.

Every piece of data you send gets a number (sequence number), and the receiver has to send back an acknowledgment (ACK) saying *"got it."* If the sender doesn't get that ACK in time, it assumes the data got lost and sends it again.

That's why TCP guarantees your data arrives — and arrives in the correct order, even if packets take different paths and show up out of sequence, TCP reassembles them correctly on the receiving end.

---

## Trade-off: Speed vs. Reliability

This reliability costs something though — **speed**. All that handshaking, numbering, and acknowledging adds overhead.

> **Key Interview Takeaway:**
> **TCP = Reliable but slower**, used for things like web browsing, email, file transfers — anywhere accuracy matters more than raw speed.

## TCP Flow Control

Picture this: you're sending files to a friend over a slow phone. If you keep sending data as fast as your connection allows, but their phone can only process it slowly, their phone's buffer fills up and starts dropping data. That's a receiver getting overwhelmed.

TCP solves this with a sliding window. Here's the actual mechanism:

- Every time the receiver sends an ACK, it also includes a number called the window size — this is literally "here's how much more data I can accept right now, in bytes."
- The sender is not allowed to send more unacknowledged data than that window size.
- As the receiver's application reads and processes data (freeing up buffer space), the window size increases again, and the sender can send more.
- If the receiver is completely full, it can even advertise a window size of 0 — telling the sender to pause completely until space frees up.

> **Key Concept:** This is a receiver-driven mechanism — it exists purely to protect one slow device from a fast sender.

---

## Congestion Control — Protecting the Network

This solves a completely different problem. Even if your friend's phone can handle data fast, the network path between you (routers, cables, wifi hops) has limited capacity. If everyone sends data at full speed, the network itself gets congested — packets queue up and start getting dropped, not because of the receiver, but because of the path.

TCP handles this in phases:

- **Slow start** — when a connection begins, TCP doesn't know the network's capacity, so it starts sending a small amount of data and doubles it with each successful round of ACKs.
- This keeps growing until either it reaches a threshold or it detects packet loss — loss is TCP's signal that "the network is congested."
- When that happens, TCP cuts its sending rate significantly, then grows again more cautiously.

> **Key Concept:** This is a sender-driven, network-aware mechanism — TCP is essentially probing the network to learn how fast it can safely go.

> **The Core Distinction, Stated Cleanly:**
> Flow control asks "can the receiver handle more?" Congestion control asks "can the network handle more?" Both cause TCP to slow down, but for entirely different reasons — one is about a single endpoint's capacity, the other is about shared infrastructure.

---

## How Connection Termination Works In TCP?

Opening a TCP connection needs mutual agreement (the handshake you already know). Closing one needs the same courtesy — because either side might still have data in flight.

![TCP 4-Way Connection Termination](../image/4-way-handshake.png)

The typical close sequence:

1. Side A finishes sending data and sends a **FIN** segment — "I have no more data to send."
2. Side B acknowledges with **ACK** — "understood, but I might still have data for you."
3. Once Side B is also done sending, it sends its own **FIN**.
4. Side A acknowledges that with a final **ACK**, and the connection fully closes.

Notice this is asymmetric — each side closes its own direction of communication independently. That's why it's sometimes called a "4-way" close, though steps 2 and 3 are often combined into one packet in practice, making it look like 3 steps.

---
