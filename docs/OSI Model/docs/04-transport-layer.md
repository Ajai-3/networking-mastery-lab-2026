# Layer 4: Transport Layer

The **Transport Layer** takes the formatted, encrypted message and handles the actual transportation of data between two devices. Its main job is to break large data into smaller pieces, send them safely, and make sure they arrive in the correct order.

---

## What It Actually Does

1. **Segmentation**: Cuts your large message into smaller, manageable chunks called **segments**.
   * Each segment contains a **Sequence Number** and a **Port Number**.
   * **Port Numbers** allow data to go to the correct application/place.
   * **Sequence Numbers** are used to rearrange chunks back into the correct segment order.
2. **Port Addressing**: Assigns a target Port Number (like Port 80/443 for web, Port 25 for email) so your computer knows which specific app should handle the incoming data.
3. **Flow & Error Control**: Controls how fast data is sent so the receiver isn't overwhelmed, and resends any missing pieces using mechanisms like **ARQ (Automatic Repeat Request)**.

---

## The 2 Main Protocols of Layer 4

* **TCP (Transmission Control Protocol)**:
  * **Reliable & Connection-Oriented**: Guarantees 100% data delivery. It provides feedback, checks if data reaches the target, tracks every packet, and resends anything that gets lost.
  * **Used for**: Web browsing (HTTPS), file downloads, emails.
* **UDP (User Datagram Protocol)**:
  * **Fast & Connectionless**: Sends data continuously without feedback or checking if the receiver got it. There is a chance of lost data, but it keeps going.
  * **Used for**: Live video streaming, online gaming, VoIP calls.

---

## Real-Life Example: Shipping a Big Furniture Set

Imagine buying a massive dining table set online:
* **Segmentation**: The table is too big for one box, so the store breaks it down into 4 smaller packages (Box 1 of 4, Box 2 of 4, etc.).
* **Port Number**: Each box is labeled with a room number (e.g., "Deliver to Dining Room") so it goes to the right place inside your house.
* **Delivery Rules**:
  * **TCP**: Like registered mail. You sign for every package, and if Box 3 is missing, you tell the store to resend Box 3 before assembling the table (connection-oriented transmission with feedback).
  * **UDP**: Like throwing newspapers onto a driveway. Fast, continuous delivery, but if one gets lost in the bushes, nobody stops the delivery truck (connectionless transmission, no feedback).

---

## Key Takeaway for Beginners

Layer 4 acts as the shipping department. It doesn't care what is inside your data—it just splits it into smaller packages, tags them with a port number, and decides whether to send them with guaranteed delivery (TCP) or maximum speed (UDP).
