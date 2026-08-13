# Layer 5: Session Layer

The **Session Layer** creates, manages, and closes the communication line (the "session") between two devices on a network.

Once Layer 6 encrypts and formats your data, Layer 5 opens the connection to the destination server, keeps that connection open while data is moving, and tears it down when you finish.

---

## What It Actually Does

1. **Session Setup & Termination**: Opens the connection when you start an action and closes it when you are done.
2. **Session Maintenance**: Keeps the connection alive during long data transfers so it doesn't drop unexpectedly.
3. **Synchronization & Checkpoints**: Places markers in big data transfers. If your connection drops halfway through, it resumes from the last marker instead of starting all over again.

---

## Real-Life Example: A Phone Call

Think of Layer 5 as managing a phone call between two people:
* **Establish**: Dialing the number and hearing the other person say "Hello" (Opening the session).
* **Maintain**: Talking back and forth without hanging up (Keeping the session alive).
* **Checkpoints**: Saying "Did you catch that last part?" if there is static on the line (Checking if data was received).
* **Terminate**: Saying "Goodbye" and hanging up the phone (Closing the session).

---

## Common Layer 5 Examples

* **NetBIOS / RPC (Remote Procedure Call)**: Used by applications to establish connections between remote servers.
* **SOCKS Proxy Protocol**: Routes network packets through a proxy server to build a session.
* **SQL Sessions**: Manages the active connection between a website and its database.

---

## Key Takeaway for Beginners

If Layer 7 creates the message and Layer 6 secures/formats it, Layer 5 acts as the connection manager that makes sure both computers stay on the line long enough to exchange the data.
