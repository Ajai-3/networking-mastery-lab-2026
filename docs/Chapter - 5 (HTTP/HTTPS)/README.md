# Chapter 5: HTTP & HTTPS

Welcome to Chapter 5 of the Networking Mastery Lab. This chapter covers **HTTP (HyperText Transfer Protocol)** and **HTTPS (HyperText Transfer Protocol Secure)** — the core Layer 7 Application Layer protocols powering the modern World Wide Web. Topics include HTTP request-response mechanics, REST methods, status codes, headers, cookies, session management, and TLS/SSL encryption.

---

## Covered Topics

- [**HTTP Basics**](docs/http-basics.md)
  - Core problem HTTP solves (Application layer protocol defining web browser/server rules)
  - Core model: Client Request $\rightarrow$ Server Response
  - HTTP over TCP (DNS $\rightarrow$ TCP 3-Way Handshake $\rightarrow$ HTTP Request/Response flow)
  - Anatomy of HTTP Requests and Responses
  - Statelessness and simulating state via Cookies/Tokens
  - HTTP evolution: HTTP/1.0, HTTP/1.1 (Keep-Alive), and HTTP/2 (Multiplexing)

- [**HTTP Methods & REST Semantics**](docs/http-methods.md)
  - Comprehensive guide to core verbs: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`
  - **Idempotency vs. Safety** matrix and classification diagram
  - `PUT` (Full replacement) vs. `PATCH` (Partial update) distinction
  - Specialized methods: `HEAD` for light metadata checks & `OPTIONS` for CORS preflight
  - Method characteristics matrix (Body, Safety, Idempotency, Caching)

- [**HTTP Status Codes**](docs/http-status-codes.md)
  - 5 Status Code Categories: `1xx` (Info), `2xx` (Success), `3xx` (Redirect), `4xx` (Client Error), `5xx` (Server Error)
  - Must-know codes: `200`, `201`, `204`, `301`, `304`, `400`, `401`, `403`, `404`, `415`, `429`, `500`, `502`, `504`
  - DevOps & interview troubleshooting matrix (Mapping status codes to responsible engineering teams)
  - Diagnostics flowchart for production failure isolation

- [**HTTPS, TLS, and SSL**](docs/https-tls-ssl.md)
  - Plain HTTP vulnerabilities (Eavesdropping, Packet Sniffing, MitM, Impersonation)
  - Hybrid Cryptography: Asymmetric Encryption (RSA/ECC) for key exchange vs. Symmetric Encryption (AES) for payload
  - X.509 Digital Certificates & Certificate Authorities (CA trust chains)
  - TLS 1.2 / 1.3 Handshake sequence diagram
  - Complete connection stack: `DNS (UDP 53)` $\rightarrow$ `TCP (443)` $\rightarrow$ `TLS` $\rightarrow$ `HTTP`
  - Port 80 (HTTP) vs. Port 443 (HTTPS)

- [**HTTP Headers, Cookies & Session Management**](docs/headers-cookies.md)
  - Header classifications: General, Request, Response, and Entity headers
  - Essential request/response headers (`Host`, `User-Agent`, `Authorization`, `Content-Type`, `Set-Cookie`, `Cache-Control`)
  - Session management flow (POST Login $\rightarrow$ `Set-Cookie` $\rightarrow$ Sub-sequent authenticated requests)
  - Cookie Security Attributes: `HttpOnly` (Defends against XSS), `Secure` (HTTPS only), `SameSite` (Defends against CSRF)
  - Comparison matrix: Cookies vs. LocalStorage vs. SessionStorage
  - CORS headers & browser security policies (`HSTS`, `CSP`, `X-Frame-Options`)
