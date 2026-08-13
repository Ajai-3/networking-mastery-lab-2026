# Layer 2: Data Link Layer (Client Side)

When your device's operating system finishes Layer 3 (adding the IP address), it hands that IP packet down to Layer 2.

Layer 2 is handled directly by your physical hardware—your Wi-Fi card chip or Ethernet port.

---

## What Layer 2 Does Before Sending

1. **Creates a Frame**: It takes the Layer 3 IP packet and puts it inside a new box called a **Frame**.
2. **Attaches MAC Addresses**:
   * **Source MAC**: The permanent hardware address stamped onto your device's network chip.
   * **Destination MAC**: The hardware address of your local Wi-Fi router (or local switch).
   * *Note*: A MAC address is a 12-digit alphanumeric value embedded in the Network Interface Card (NIC) of your computer.
3. **Adds Error Check (Trailer)**: It attaches a small math code (**CRC** - Cyclic Redundancy Check) at the end of the frame so the router can check if any data got corrupted during transmission.

---

## The Only Purpose of Layer 2

Layer 2 does not care about Google, Yahoo, or global internet paths. Its only job is to safely transport the packet across the physical space in your room—from your device's network chip to your local router's antenna or wire.

Once the frame is built, Layer 2 hands it to Layer 1, which blasts those bits over the air or down the wire.
