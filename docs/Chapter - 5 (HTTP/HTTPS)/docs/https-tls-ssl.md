# HTTPS, TLS, and SSL

## Covered Topics

- [Why HTTPS is Necessary (HTTP Vulnerabilities)](#why-https-is-necessary-http-vulnerabilities)
- [Symmetric vs. Asymmetric Encryption](#symmetric-vs-asymmetric-encryption)
- [Digital Certificates & Certificate Authorities (CA)](#digital-certificates--certificate-authorities-ca)
- [The TLS 1.2 / TLS 1.3 Handshake Sequence](#the-tls-12--tls-13-handshake-sequence)
- [Complete Network Connection Stack (DNS -> TCP -> TLS -> HTTP)](#complete-network-connection-stack-dns---tcp---tls---http)
- [HTTPS Port Differences (80 vs. 443)](#https-port-differences-80-vs-443)

---

## Why HTTPS is Necessary (HTTP Vulnerabilities)

Plain **HTTP (Port 80)** transmits all request and response data in unencrypted **plaintext**. 

### Risks of Plain HTTP:
1. **Eavesdropping (Packet Sniffing):** Anyone on the network path (Wi-Fi router, ISP, malicious attacker) can intercept and read sensitive data such as passwords, credit cards, and session cookies.
2. **Man-in-the-Middle (MitM) Attacks:** Attackers can intercept network packets, modify the content in transit (e.g., injecting malicious scripts or ads), and forward altered packets to the victim.
3. **Impersonation:** Without cryptographic identity verification, clients cannot prove that they are connecting to the legitimate server instead of a fake rogue server.

**HTTPS (HyperText Transfer Protocol Secure)** solves this by wrapping standard HTTP traffic inside an encrypted **TLS (Transport Layer Security)** tunnel on **Port 443**.

---

## Symmetric vs. Asymmetric Encryption

HTTPS uses a hybrid cryptographic approach combining both asymmetric and symmetric encryption to achieve maximum security and performance.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Hybrid Encryption Model                         │
├───────────────────────────────────┬────────────────────────────────────┤
│   Asymmetric Encryption (RSA/ECC) │   Symmetric Encryption (AES-GCM)   │
├───────────────────────────────────┼────────────────────────────────────┤
│ • Uses Public & Private Key pair  │ • Uses single Shared Session Key   │
│ • Slow & computationally heavy    │ • Fast & lightweight processing    │
│ • Used ONLY during TLS Handshake  │ • Used for encrypting ALL actual   │
│   to safely exchange Session Key  │   HTTP data payload traffic        │
└───────────────────────────────────┴────────────────────────────────────┘
```

### 1. Asymmetric Encryption (Public-Key Cryptography)
- **Keys:** Uses a **Public Key** (shared with everyone) and a **Private Key** (kept secret on the web server).
- **Mechanism:** Data encrypted with the Public Key can only be decrypted by the matching Private Key.
- **Use Case:** Used exclusively during the **TLS Handshake** to verify server identity and securely exchange a secret session key without eavesdroppers stealing it.

### 2. Symmetric Encryption (Secret-Key Cryptography)
- **Keys:** Uses a single **Shared Session Key** for both encryption and decryption.
- **Mechanism:** Extremely fast and efficient hardware-accelerated algorithms (e.g., AES-128, AES-256).
- **Use Case:** Once the TLS Handshake establishes the Shared Session Key, all subsequent HTTP request/response payloads are encrypted using symmetric encryption.

---

## Digital Certificates & Certificate Authorities (CA)

How does your browser know that a server presenting a public key is actually `google.com` and not an attacker?

### 1. TLS/SSL Certificates
An X.509 Digital Certificate binds a domain name (e.g., `example.com`) to the server's cryptographic Public Key.

### 2. Certificate Authorities (CAs)
Trusted third-party organizations (e.g., Let's Encrypt, DigiCert, Cloudflare, AWS Certificate Manager - ACM) digitally sign certificates after verifying domain ownership.

### 3. Verification Chain
Browsers come pre-installed with a list of trusted **Root CA Certificates**. When connecting to an HTTPS site:
1. Server sends its certificate signed by an Intermediate CA.
2. Browser verifies the signature back to a trusted Root CA in its trust store.
3. If valid, browser displays the green padlock; if untrusted or expired, browser blocks connection (`NET::ERR_CERT_COMMON_NAME_INVALID`).

---

## The TLS 1.2 / TLS 1.3 Handshake Sequence

Before any HTTP request headers or HTML body can be sent, the TLS Handshake executes on top of the established TCP connection.

```
Client                                                  Server
  │                                                       │
  │ ─── 1. ClientHello (Cipher suites, TLS version) ───►  │
  │                                                       │
  │  ◄── 2. ServerHello, Certificate, Key Exchange ────── │
  │                                                       │
  │ [Verify Certificate & Generate Shared Session Key]    │
  │                                                       │
  │ ─── 3. Finished (Encrypted with Session Key) ───────►  │
  │  ◄── 4. Finished (Encrypted with Session Key) ─────── │
  │                                                       │
  ├───────────────────────────────────────────────────────┤
  │    Symmetric Encrypted HTTP Traffic (Port 443)        │
```

### Handshake Steps:
1. **ClientHello:** Client sends supported TLS versions (TLS 1.2/1.3), cipher suites, and a random string.
2. **ServerHello & Certificate:** Server selects cipher suite, sends its digital certificate (containing public key), and a random string.
3. **Key Exchange & Verification:** Client verifies certificate with Root CA, generates pre-master secret, and computes the **Shared Symmetric Session Key**.
4. **Finished:** Both sides send encrypted test messages to confirm symmetric encryption works.
5. **Secure HTTP Data Transmission:** Application payload (HTTP requests/responses) flows securely encrypted using AES.

*(Note: TLS 1.3 optimizes this handshake from 2 round-trips to just **1 RTT** or **0-RTT** for resumed connections).*

---

## Complete Network Connection Stack (DNS -> TCP -> TLS -> HTTP)

The full end-to-end lifecycle when navigating to `https://example.com`:

$$\text{1. DNS Lookup (UDP 53)} \longrightarrow \text{2. TCP 3-Way Handshake (Port 443)} \longrightarrow \text{3. TLS Handshake (Cipher/Key Exchange)} \longrightarrow \text{4. Encrypted HTTP Data Transfer}$$

---

## HTTPS Port Differences (80 vs. 443)

| Feature | HTTP | HTTPS |
| :--- | :--- | :--- |
| **Protocol** | Plaintext HTTP | HTTP over TLS/SSL |
| **Default Port** | **Port 80** | **Port 443** |
| **Security** | Unencrypted (Vulnerable to sniffing & MitM) | End-to-End Encrypted (Confidential & Authentic) |
| **Certificate Needed?** | No | Yes (TLS Certificate) |
| **Browser Indicator** | Displays "Not Secure" warning | Displays padlock icon |
