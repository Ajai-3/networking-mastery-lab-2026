# TCP 3-Way Handshake & Connection Lifecycle

## Covered Topics 

- [Handshake Packet Exchange & Sequence Math](#handshake-packet-exchange--sequence-math)
- [TCP State Transitions](#tcp-state-transitions)
- [Connection Termination (4-Way Close)](#connection-termination-4-way-close)
- [Security & Edge Cases](#security--edge-cases)

---

## Handshake Packet Exchange & Sequence Math

While `tcp.md` introduces the concept, the technical core of the 3-way handshake lies in **Initial Sequence Number (ISN)** synchronization and **ACK tracking math**.

![TCP 3-Way Handshake Diagram](../image/3-way-handshake.png)

```
Client (Host A)                                 Server (Host B)
      |                                                |
      | -------------- 1. SYN (Seq=x) ---------------> |  (Client: SYN-SENT)
      |                                                |  (Server: SYN-RCVD)
      | <------- 2. SYN-ACK (Seq=y, Ack=x+1) --------- |
      |                                                |
      | -------------- 3. ACK (Seq=x+1, Ack=y+1) ----> |  (Both: ESTABLISHED)
      |                                                |
```

### Step-by-Step Breakdown

1. **Step 1 — `SYN` (Synchronize):**
   - **Flags:** `[SYN]`
   - **Parameters:** `Seq = x` (Client's randomly generated Initial Sequence Number - ISN)
   - **Action:** Client requests to establish a connection. Client enters `SYN-SENT` state.

2. **Step 2 — `SYN-ACK` (Synchronize-Acknowledge):**
   - **Flags:** `[SYN, ACK]`
   - **Parameters:** `Seq = y` (Server's random ISN), `Ack = x + 1` (Acknowledging client's `SYN`)
   - **Action:** Server acknowledges client's request and sends its own sequence number. Server enters `SYN-RCVD` state.

3. **Step 3 — `ACK` (Acknowledge):**
   - **Flags:** `[ACK]`
   - **Parameters:** `Seq = x + 1`, `Ack = y + 1` (Acknowledging server's `SYN`)
   - **Action:** Client confirms receipt of server's `SYN`. Both endpoints enter `ESTABLISHED` state and can now exchange application payload data.

> **Why random ISNs?**
> Initial Sequence Numbers are randomized rather than starting at 0 for **security**. This prevents attackers from guessing sequence numbers to hijack active TCP connections or inject malicious packets (TCP Sequence Prediction Attack).

---

## TCP State Transitions

During the handshake and session lifecycle, both endpoints transition through official TCP states:

| Endpoint | Initial State | Intermediate State | Final State |
| :--- | :--- | :--- | :--- |
| **Client** | `CLOSED` | `SYN-SENT` | `ESTABLISHED` |
| **Server** | `LISTEN` (passive open) | `SYN-RCVD` | `ESTABLISHED` |

---

## Connection Termination (4-Way Close)

Closing a connection requires an independent teardown sequence for each direction of communication.

![TCP 4-Way Connection Termination Diagram](../image/4-way-handshake.png)


1. **Client sends `FIN`:** Client closes its writing side and enters `FIN-WAIT-1`.
2. **Server responds `ACK`:** Server acknowledges `FIN` and enters `CLOSE-WAIT`. Client enters `FIN-WAIT-2`.
3. **Server sends `FIN`:** Once server finishes sending remaining data, it sends `FIN` and enters `LAST-ACK`.
4. **Client responds `ACK`:** Client acknowledges and enters `TIME-WAIT` (waiting 2 MSL / Maximum Segment Lifetime before returning to `CLOSED` to absorb lingering packets). Server enters `CLOSED`.

---

## Security & Edge Cases

### 1. SYN Flood Attack (DDoS)
An attacker sends thousands of `SYN` packets with spoofed source IPs and never responds with the final `ACK`. The server allocates memory for each half-open connection until its `SYN-RCVD` queue is exhausted, crashing or blocking legitimate users.

### 2. Defense: SYN Cookies
To mitigate SYN floods, servers generate **SYN Cookies**. Instead of allocating memory state upon receiving a `SYN`, the server encodes connection parameters inside the `SYN-ACK` sequence number (`y`). Memory is allocated only when the client returns a valid `ACK` with `Ack = y + 1`.

### 3. Reset (`RST`) Packets
If a packet arrives for a closed port or an invalid connection state, the receiving OS replies with a TCP packet containing the **`RST` (Reset)** flag to instantly tear down the connection.
