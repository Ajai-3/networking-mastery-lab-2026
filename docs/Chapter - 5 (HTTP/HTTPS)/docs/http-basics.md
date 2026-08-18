# HTTP — HyperText Transfer Protocol

## Covered Topics 

- [What Problem HTTP Solves](#what-problem-http-solves)
- [Core Concept: Request-Response](#core-concept-request-response)
- [HTTP Runs on Top of TCP](#http-runs-on-top-of-tcp)
- [HTTP Methods — The "Verbs" of a Request](#http-methods--the-verbs-of-a-request)
- [Anatomy of a Request & Response](#anatomy-of-a-request--response)
- [Statelessness — How State is Simulated](#statelessness--how-state-is-simulated)
- [HTTP Evolution: HTTP/1.1 vs. HTTP/2](#http-evolution-http11-vs-http2)

---

## What Problem HTTP Solves

DNS gets you the IP address, TCP establishes a reliable connection — but neither of those actually knows how to ask for a webpage or send back HTML content. 

**HTTP (HyperText Transfer Protocol)** is the Layer 7 (Application Layer) protocol that defines how a browser and a web server talk to each other once connected: what a request looks like, what a response looks like, and the rules both sides follow.

---

## Core Concept: Request-Response

HTTP works on a simple model: your browser (the client) sends a **request**, and the server sends back a **response**. 

That's it. Every single web interaction is one request, one response.

---

## HTTP Runs on Top of TCP

This connects directly to what you already know: before any HTTP request can happen, **TCP's 3-way handshake must complete first**. 

The real end-to-end network sequence is:

1. **DNS Resolution:** Translates domain name to IP address.
2. **TCP Connection:** 3-Way Handshake (`SYN` $\rightarrow$ `SYN-ACK` $\rightarrow$ `ACK`) establishes connection on Port 80 (HTTP) or Port 443 (HTTPS).
3. **HTTP Request:** Client sends request headers & payload over the open TCP connection.
4. **HTTP Response:** Server returns status code, response headers & payload.
5. **Connection Closure / Reuse:** Connection closes (or stays open via Keep-Alive).

---

## HTTP Methods — The "Verbs" of a Request

Each HTTP request specifies what action it wants to perform:

- **`GET`:** Retrieve data (loading a webpage, fetching a resource). Does not change anything on the server.
- **`POST`:** Send data to the server to create something new (submitting a form, creating a record).
- **`PUT`:** Update / replace an existing resource entirely.
- **`PATCH`:** Partially update an existing resource.
- **`DELETE`:** Remove a resource from the server.

*(For a deep dive into Idempotency, Safety, and REST API conventions, see [http-methods.md](./http-methods.md)).*

---

## Anatomy of a Request & Response

### 1. Anatomy of an HTTP Request
- **Request Line:** Method (`GET`, `POST`, etc.) + URL Path (e.g., `/users/123`) + HTTP Version (`HTTP/1.1`).
- **Headers:** Metadata about the request (e.g., `Content-Type`, `Authorization` tokens, `User-Agent`, `Cookie`).
- **Body (Optional):** Used in `POST`, `PUT`, and `PATCH` to transmit actual payload data (JSON, form data). *Not used in `GET` requests.*

### 2. Anatomy of an HTTP Response
- **Status Line:** HTTP Version + Status Code (e.g., `200 OK`, `404 Not Found`, `500 Internal Server Error`). *(See [http-status-codes.md](./http-status-codes.md)).*
- **Headers:** Metadata about the response (`Content-Type: application/json`, `Cache-Control`, `Set-Cookie`).
- **Body:** The actual payload content (HTML markup, JSON data, images, CSS/JS files).

---

## Statelessness — How State is Simulated

**HTTP is stateless** — each request is completely independent. The server doesn't remember anything about your previous request by default. 

This is why **cookies, sessions, and authentication tokens (JWTs)** exist — they are mechanisms used to "fake" state on top of a stateless protocol. 
> **Example:** A session cookie or `Bearer token` header tells the server: *"This request belongs to the same logged-in user who authenticated 5 minutes ago."*

---

## HTTP Evolution: HTTP/1.1 vs. HTTP/2

- **HTTP/1.0 (Old):** Opened a new TCP connection for every single request — highly wasteful.
- **HTTP/1.1 (Keep-Alive):** Introduced **persistent connections** (`Keep-Alive`), allowing multiple HTTP requests to reuse the same TCP connection instead of performing a fresh 3-way handshake for every asset.
- **HTTP/2 (Multiplexing):** Improved performance further with **multiplexing** — sending multiple requests and responses concurrently over a single TCP connection simultaneously without head-of-line blocking.