# HTTP Headers, Cookies, and Session Management

## Covered Topics

- [HTTP Headers Anatomy & Categories](#http-headers-anatomy--categories)
- [Essential Request & Response Headers](#essential-request--response-headers)
- [Cookies & Session Management](#cookies--session-management)
- [Cookie Security Flags (HttpOnly, Secure, SameSite)](#cookie-security-flags-httponly-secure-samesite)
- [Cookies vs. LocalStorage vs. SessionStorage](#cookies-vs-localstorage-vs-sessionstorage)
- [CORS & Security Headers Overview](#cors--security-headers-overview)

---

## HTTP Headers Anatomy & Categories

HTTP headers are key-value pairs separated by a colon (`Header-Name: Value`) sent in both requests and responses. They convey metadata about the client, server, payload data, caching rules, and authentication credentials.

### 4 Main Header Categories:
1. **General Headers:** Apply to both requests and responses, but without relation to the body payload (e.g., `Connection`, `Cache-Control`).
2. **Request Headers:** Sent by client to server containing metadata about the browser, accepted content types, or credentials (e.g., `User-Agent`, `Authorization`, `Accept`).
3. **Response Headers:** Sent by server to client containing server info and authentication requests (e.g., `Server`, `Set-Cookie`, `Access-Control-Allow-Origin`).
4. **Entity / Representation Headers:** Define payload body metadata (e.g., `Content-Type`, `Content-Length`, `Content-Encoding`).

---

## Essential Request & Response Headers

### Core Request Headers
- **`Host`:** Domain name of server (required in HTTP/1.1 for virtual hosting). `Host: example.com`
- **`User-Agent`:** Browser/OS/device details of the client. `User-Agent: Mozilla/5.0...`
- **`Accept`:** Media types client can understand. `Accept: application/json, text/html`
- **`Content-Type`:** Format of payload sent in request body. `Content-Type: application/json`
- **`Authorization`:** Credentials for client authentication. `Authorization: Bearer <JWT_TOKEN>`
- **`Cookie`:** Previously stored HTTP cookies sent back to server. `Cookie: session_id=xyz123`

### Core Response Headers
- **`Content-Type`:** Format of payload returned by server. `Content-Type: application/json; charset=utf-8`
- **`Content-Length`:** Size of response payload in bytes. `Content-Length: 4096`
- **`Set-Cookie`:** Sends a cookie from server to client browser. `Set-Cookie: session_id=xyz123; Secure; HttpOnly`
- **`Cache-Control`:** Directives for browser/CDN caching. `Cache-Control: no-cache, max-age=3600`
- **`Location`:** Redirect URL used with 301/302 responses. `Location: https://example.com/new-page`

---

## Cookies & Session Management

Because **HTTP is stateless**, servers use HTTP Cookies to identify clients and preserve state across requests (such as user authentication, shopping carts, and user preferences).

```
Client (Browser)                                         Server
   │                                                        │
   │ ─── 1. POST /login (username, password) ────────────►  │
   │                                                        │
   │                                           [Authenticate User]
   │                                           [Generate Session ID]
   │                                                        │
   │  ◄── 2. 200 OK + Set-Cookie: session_id=xyz123 ─────── │
   │                                                        │
   │ [Browser stores cookie automatically]                 │
   │                                                        │
   │ ─── 3. GET /dashboard + Cookie: session_id=xyz123 ──►  │
   │                                                        │
   │                                           [Validate Session ID]
   │  ◄── 4. 200 OK (Return Private User Dashboard) ─────── │
```

---

## Cookie Security Flags (HttpOnly, Secure, SameSite)

To protect session cookies against theft via Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF) attacks, servers configure security attributes in the `Set-Cookie` header:

### 1. `HttpOnly`
- **Protection:** Prevents JavaScript (e.g., `document.cookie`) from reading or accessing the cookie.
- **Defense:** Mitigates **XSS (Cross-Site Scripting)** attacks aimed at stealing session tokens.

### 2. `Secure`
- **Protection:** Instructs browser to transmit cookie **only over encrypted HTTPS (Port 443)** connections.
- **Defense:** Prevents cookie sniffing over unencrypted Wi-Fi / HTTP networks.

### 3. `SameSite`
Controls whether cookies are sent with cross-site requests to defend against **CSRF (Cross-Site Request Forgery)** attacks:
- **`SameSite=Strict`:** Cookie is never sent in cross-site requests (e.g., following a link from an external site). Maximum security.
- **`SameSite=Lax`:** Cookie is withheld on cross-site sub-requests (e.g., images or frames), but sent when a user navigates to origin site. Default modern browser behavior.
- **`SameSite=None`:** Cookie sent in all cross-site requests (requires `Secure` attribute).

---

## Cookies vs. LocalStorage vs. SessionStorage

| Feature | HTTP Cookie | LocalStorage | SessionStorage |
| :--- | :--- | :--- | :--- |
| **Capacity** | ~4 KB | ~5-10 MB | ~5 MB |
| **Sent with HTTP Requests?** | **Automatically sent with every HTTP request** | No (Client-side JS only) | No (Client-side JS only) |
| **Expiration** | Set via `Expires` / `Max-Age` | Persistent until explicitly cleared | Cleared when browser tab closes |
| **JS Access** | Blockable with `HttpOnly` flag | Accessible by JS (Vulnerable to XSS) | Accessible by JS (Vulnerable to XSS) |
| **Primary Use Case** | Session Tokens & Authentication | Offline App Data / Theme State | Single-tab Form State |

---

## CORS & Security Headers Overview

### 1. CORS (Cross-Origin Resource Sharing)
By default, browsers enforce the **Same-Origin Policy (SOP)**, blocking web pages from making AJAX requests to a different domain/port.
- Server uses CORS headers to explicitly grant access:
  - `Access-Control-Allow-Origin: https://app.example.com`
  - `Access-Control-Allow-Methods: GET, POST, PUT`

### 2. Core Security Headers
- **`Strict-Transport-Security` (HSTS):** Forces browser to use HTTPS only.
- **`Content-Security-Policy` (CSP):** Restricts sources from which scripts, CSS, and images can load to prevent XSS.
- **`X-Frame-Options`:** Prevents clickjacking by disabling embedding inside `<iframe>`.
