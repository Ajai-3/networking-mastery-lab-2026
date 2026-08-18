# Forward Proxy vs. Reverse Proxy

## Covered Topics

- [Proxy Direction Breakdown](#proxy-direction-breakdown)
- [Forward Proxy (Client-Side Proxy)](#forward-proxy-client-side-proxy)
- [Reverse Proxy (Server-Side Proxy)](#reverse-proxy-server-side-proxy)
- [Side-by-Side Comparison Matrix](#side-by-side-comparison-matrix)
- [Real-World Cloud Connection (Cloudflare & Nginx)](#real-world-cloud-connection-cloudflare--nginx)

---

## Proxy Direction Breakdown

![Forward Proxy vs Reverse Proxy Diagram](../image/proxy.png)

The distinction between a **Forward Proxy** and a **Reverse Proxy** comes down entirely to **which side of the connection the proxy represents and protects**:

> **The Golden Memory Rule:**
> - **Forward Proxy** $\rightarrow$ Sits in front of the **Client** (Protects the user).
> - **Reverse Proxy** $\rightarrow$ Sits in front of the **Server** (Protects the backend infrastructure).

---

## Forward Proxy (Client-Side Proxy)

- **Definition:** A proxy server that sits in front of one or more client devices. When a user requests a website, the forward proxy intercepts the request and sends it out to the internet on the client's behalf.
- **What the Internet Sees:** Destination servers see the **Forward Proxy's IP address**, never the client's actual IP address.
- **Common Use Cases:**
  1. **Anonymity & Privacy:** Hiding client IP addresses.
  2. **Corporate Content Filtering:** Blocking employees from accessing malicious or non-work-related websites.
  3. **Bypassing Restrictions:** Overcoming local network geo-blocks or ISP restrictions.

---

## Reverse Proxy (Server-Side Proxy)

- **Definition:** A proxy server that sits in front of one or more origin web servers. It intercepts all incoming requests from internet clients and routes them to the appropriate internal backend server.
- **What the Client Sees:** Clients talk directly to the **Reverse Proxy's IP address** and have no knowledge of the real origin server IPs behind it.
- **Common Use Cases:**
  1. **Hiding Backend Infrastructure:** Insulates origin servers from direct public internet scanning and attacks.
  2. **Load Balancing:** Distributes incoming traffic across backend application instances.
  3. **SSL/TLS Termination:** Handles CPU-heavy HTTPS decryption/encryption at the proxy edge, relieving backend servers.
  4. **CDN Caching:** Stores static web assets (images, CSS, JS) at the proxy edge to serve users faster.

---

## Side-by-Side Comparison Matrix

| Attribute | Forward Proxy | Reverse Proxy |
| :--- | :--- | :--- |
| **Sits In Front Of** | **Client Devices** | **Web / Application Servers** |
| **Protects / Hides** | Hides the **Client's IP** from destination servers | Hides the **Origin Server's IP** from internet clients |
| **Initiator** | Configured by the client / internal LAN | Deployed by the server owner / infrastructure engineer |
| **Primary Goal** | Privacy, filtering, client anonymity | Load balancing, security, SSL termination, caching |
| **Example Software** | Squid, Charles Proxy, VPN gateways | Nginx, HAProxy, Cloudflare Edge, AWS ALB |

---

## Real-World Cloud Connection (Cloudflare & Nginx)

This connects directly to what you learned about Cloudflare:
- When Cloudflare acts as a **CDN & Security Shield** ("Orange Cloud" enabled), it is acting as a **Reverse Proxy**.
- Public DNS queries for your domain resolve to **Cloudflare's Edge IP**.
- Cloudflare receives user HTTP requests, filters out DDoS attacks, serves cached assets, and proxies clean traffic back to your origin server's private IP.