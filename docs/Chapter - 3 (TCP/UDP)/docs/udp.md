# UDP - User Datagram Protocol

## Covered Topics 

- [What is UDP & Why Do We Need It?](#what-is-udp--why-do-we-need-it)
- [The Connectionless Flow](#the-connectionless-flow)
- [No Reliability Guarantees](#no-reliability-guarantees)
- [Why Use UDP? (Speed over Perfection)](#why-use-udp-speed-over-perfection)
- [Where UDP is Used](#where-udp-is-used)
- [UDP Header Size](#udp-header-size)
- [Key Interview Takeaway](#key-interview-takeaway)

---

## What is UDP & Why Do We Need It?

UDP stands for User Datagram Protocol. Think of it like sending a postcard — you write the message, drop it in the mailbox, and move on. You don't call ahead, and you don't wait for a receipt confirming it was read.

---

## The Connectionless Flow

Unlike TCP, there is no handshake. Data is fired off immediately:

- **Fire:** Your device packages the data and sends it — *"here is the message."*
- **Forget:** No reply or confirmation is expected — *"hope you got it."*
- **Stream:** The next piece of data is sent right away, whether the previous one made it or not.

Unlike TCP, there's no handshake. No SYN, no SYN-ACK, no ACK. The sender just sends the data straight away. No setup, no teardown.

---

## No Reliability Guarantees

This is the biggest contrast with everything you just learned in TCP:

- **No acknowledgments** — the sender has no idea if the data arrived.
- **No retransmission** — if a packet is lost, UDP does nothing about it. It's just gone.
- **No ordering** — packets can arrive in a different order than they were sent, and UDP won't reassemble or fix that.
- **No flow control, no congestion control** — UDP sends at whatever rate the application tells it to, regardless of receiver or network capacity.

> **Why does this matter?**
> Because UDP is connectionless — it prioritizes speed over guaranteed delivery, making it ideal for live video, voice calls, and online gaming where real-time speed matters more than catching a lost frame.

---

## Why Use UDP? (Speed over Perfection)

So why would anyone use something this "unreliable"?

Because all that TCP overhead — handshakes, ACKs, retransmission, ordering — costs time. For some applications, a little bit of lost data is way less bad than the delay caused by TCP trying to fix it.

Think about a live video call. If one tiny packet of video data gets lost, you might see a one-frame glitch — barely noticeable, and by the time TCP would've detected the loss and retransmitted it, that moment in the call is already over. Nobody wants to "pause and wait" for a retransmitted frame in a live call — better to just drop it and keep moving.

---

## Where UDP is Used

- **Video/audio streaming, video calls** (speed matters more than perfect accuracy)
- **Online gaming** (real-time position updates — an old lost packet is useless anyway once a new one exists)
- **DNS lookups** (small, quick request-response, doesn't need a full handshake for one tiny query)
- **VoIP** (voice calls)

---

## UDP Header Size

UDP has a much smaller header than TCP because it doesn't need to carry all that connection-tracking information (sequence numbers, ACK numbers, window size, etc.). This makes UDP lighter and faster to process, on top of skipping the handshake.

---

## Key Interview Takeaway

The key trade-off to remember for interviews:

- **TCP** = reliable, ordered, slower, more overhead.
- **UDP** = unreliable, unordered, faster, minimal overhead.

> **Conclusion:** Neither is "better" — it depends entirely on whether your application needs guaranteed delivery or needs speed more than perfection.