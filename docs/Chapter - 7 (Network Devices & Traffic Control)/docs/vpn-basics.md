# VPN Basics — Virtual Private Networks

## Covered Topics

- [What is a VPN?](#what-is-a-vpn)
- [How a VPN Works (Encrypted Tunneling)](#how-a-vpn-works-encrypted-tunneling)
- [Key Use Cases for VPNs](#key-use-cases-for-vpns)
- [Crucial Distinction: VPN vs. NAT](#crucial-distinction-vpn-vs-nat)

---

## What is a VPN?

A **VPN (Virtual Private Network)** is a technology that creates a secure, encrypted tunnel over a public or untrusted network (like the internet), protecting your data and masking your physical location.

---

## How a VPN Works (Encrypted Tunneling)

When you connect to a VPN:

```
[ Client Laptop ] ──► [ Encrypted VPN Tunnel ] ──► [ VPN Server ] ──► ( Internet ) ──► [ Web Server ]
```

1. **Tunneling & Encryption:** All traffic leaving your device is encrypted before traveling across your local Wi-Fi or ISP network.
2. **IP Masking:** Your traffic exits to the public internet through the **VPN Server's IP address** and geographic location, effectively hiding your real IP address from web servers.
3. **Decryption:** Return packets arrive back at the VPN server, get encrypted inside the tunnel, and decrypt locally on your device.

---

## Key Use Cases for VPNs

1. **Security on Untrusted Networks:** Protects passwords and session cookies from packet sniffers when connected to open airport or coffee shop Wi-Fi.
2. **Corporate Remote Access (Site-to-Site / Client VPN):** Allows remote employees to securely connect to private AWS VPCs or internal corporate office networks from home.
3. **Privacy & Anonymity:** Hides internet browsing habits from local ISPs.
4. **Bypassing Geo-Restrictions:** Accesses content restricted to specific geographical regions.

---

## Crucial Distinction: VPN vs. NAT

Understanding how VPN differs from NAT is a frequent networking interview topic:

| Feature | NAT (Network Address Translation) | VPN (Virtual Private Network) |
| :--- | :--- | :--- |
| **Core Problem Solved** | **Addressing Problem:** Enables private IPs (`192.168.x.x`) to communicate on the public internet | **Security & Privacy Problem:** Encrypts data and masks identity over untrusted paths |
| **Necessity** | **Mandatory** for private network connectivity | **Optional** (Chosen for security/privacy) |
| **Encryption** | **No Encryption** (Translates IP headers only) | **Full End-to-End Encryption** (IPsec, OpenVPN, WireGuard) |
| **Layer** | Layer 3 (Network Layer) | Layer 3 / Layer 4 Encapsulation Tunnel |