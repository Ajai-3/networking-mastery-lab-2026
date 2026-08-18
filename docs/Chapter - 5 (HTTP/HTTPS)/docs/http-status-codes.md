# HTTP Status Codes

## Covered Topics

- [Status Code Category Overview](#status-code-category-overview)
- [1. 1xx Informational Responses](#1-1xx-informational-responses)
- [2. 2xx Success Responses](#2-2xx-success-responses)
- [3. 3xx Redirection Responses](#3-3xx-redirection-responses)
- [4. 4xx Client Error Responses](#4-4xx-client-error-responses)
- [5. 5xx Server Error Responses](#5-5xx-server-error-responses)
- [DevOps & Interview Core Status Codes to Memorize](#devops--interview-core-status-codes-to-memorize)
- [Troubleshooting Decision Flowchart](#troubleshooting-decision-flowchart)

---

## Status Code Category Overview

HTTP status codes are 3-digit integers returned by a web server in response to a client's request. The first digit defines the general class of the response:

| Code Range | Category | Meaning | Responsibility |
| :--- | :--- | :--- | :--- |
| **`1xx`** | **Informational** | Request received, process continuing | Protocol Level |
| **`2xx`** | **Success** | Action successfully received, understood, and accepted | Client & Server OK |
| **`3xx`** | **Redirection** | Further action must be taken to complete request | Client / Location Header |
| **`4xx`** | **Client Error** | Request contains bad syntax or cannot be fulfilled | **Client Side Issue** |
| **`5xx`** | **Server Error** | Server failed to fulfill an apparently valid request | **Server Side Issue** |

---

## 1. 1xx Informational Responses

- **`100 Continue`:** Server received request headers; client should proceed to send the request body.
- **`101 Switching Protocols`:** Server agrees to switch protocols requested by client via `Upgrade` header (e.g., upgrading HTTP to **WebSockets**).

---

## 2. 2xx Success Responses

- **`200 OK`:** Standard successful HTTP request. Response body contains requested data.
- **`201 Created`:** Request succeeded and a new resource was created (commonly returned after a successful `POST` request). Includes a `Location` header.
- **`202 Accepted`:** Request accepted for processing, but processing has not completed (used in asynchronous background jobs).
- **`204 No Content`:** Request succeeded, but server intentionally returns no response body (commonly returned after `DELETE` or `PUT` operations).

---

## 3. 3xx Redirection Responses

- **`301 Moved Permanently`:** Target resource has been assigned a new permanent URI. Future requests should use the new URL in `Location` header. Browser caches this redirect.
- **`302 Found (Temporary Redirect)`:** Target resource resides temporarily under a different URI. Browser does not cache redirect permanently.
- **`304 Not Modified`:** Client cache condition met (`If-Modified-Since` / `ETag`). Indicates cached copy is still fresh; server returns no body to save bandwidth.

---

## 4. 4xx Client Error Responses

*Errors caused by invalid client requests, bad syntax, missing credentials, or non-existent endpoints.*

- **`400 Bad Request`:** Server cannot parse request payload (invalid JSON syntax, missing required fields).
- **`401 Unauthorized`:** Authentication is required and has failed or not been provided (missing/invalid `Authorization` header or Bearer token).
- **`403 Forbidden`:** Server understood credentials, but client lacks permissions to access resource (e.g., normal user trying to access admin route).
- **`404 Not Found`:** Server cannot find requested URI path.
- **`405 Method Not Allowed`:** Request method is known by server, but not supported for target resource (e.g., sending `POST` to a read-only endpoint).
- **`409 Conflict`:** Request conflicts with current state of server (e.g., registering an email that already exists).
- **`415 Unsupported Media Type`:** Server refuses request because body payload format is unsupported (e.g., sending `Content-Type: text/plain` or XML to an API endpoint expecting `application/json`).
- **`429 Too Many Requests`:** Client has exceeded rate limit threshold. Accompanied by `Retry-After` header.

---

## 5. 5xx Server Error Responses

*Errors caused by server crashes, unhandled backend exceptions, gateway timeouts, or upstream network failures.*

- **`500 Internal Server Error`:** Generic server error indicating an unhandled exception or crash in backend code.
- **`502 Bad Gateway`:** Server acting as a gateway or reverse proxy (e.g., Nginx, ALB) received an invalid response from upstream application server (e.g., Node.js, Gunicorn process down).
- **`503 Service Unavailable`:** Server is currently unable to handle request due to temporary overload or maintenance.
- **`504 Gateway Timeout`:** Reverse proxy/gateway timed out waiting for upstream application server to respond.

---

## DevOps & Interview Core Status Codes to Memorize

| Status Code | Reason Phrase | Primary Cause | Who Fixes It? |
| :--- | :--- | :--- | :--- |
| **`200`** | OK | Request succeeded | — |
| **`201`** | Created | Resource successfully created | — |
| **`204`** | No Content | Operation successful, no body returned | — |
| **`301`** | Moved Permanently | Permanent URL change (SEO redirect) | Web Admin |
| **`304`** | Not Modified | Cached copy reused (saves bandwidth) | Browser / CDN |
| **`400`** | Bad Request | Invalid JSON / missing fields | Frontend Dev |
| **`401`** | Unauthorized | Missing or invalid auth token | Frontend / User |
| **`403`** | Forbidden | Authenticated, but insufficient roles | IAM / Admin |
| **`404`** | Not Found | Incorrect endpoint URL | User / Frontend |
| **`415`** | Unsupported Media Type | Unsupported `Content-Type` header (e.g., text vs JSON) | Frontend Dev |
| **`429`** | Too Many Requests | Exceeded API rate limits | Client (Backoff) |
| **`500`** | Internal Server Error | Unhandled backend code crash | Backend Dev |
| **`502`** | Bad Gateway | Nginx/ALB cannot talk to app process | DevOps / SRE |
| **`504`** | Gateway Timeout | App server processing took too long | Backend / SRE |

---

## Troubleshooting Decision Flowchart

When diagnosing HTTP response codes in production:

```
                          Received HTTP Status Code
                                     │
             ┌───────────────────────┼───────────────────────┐
             ▼                       ▼                       ▼
           2xx/3xx                  4xx                     5xx
             │                       │                       │
     Request Succeeded       Client Side Error       Server Side Error
     (Normal Behavior)               │                       │
                             ┌───────┴───────┐       ┌───────┴───────┐
                             ▼               ▼       ▼               ▼
                           401/403        400/404   502 Bad Gateway 504 Timeout
                             │               │       │               │
                         Auth Issue      URL / JSON  App Process     Backend Query
                         Check Token     Check Path  Down (Node/Py)  Too Slow
```
