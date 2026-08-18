# HTTP Methods & REST Semantics

## Covered Topics

- [Core HTTP Methods Breakdown](#core-http-methods-breakdown)
- [Idempotency vs. Safety (Interview Favorite)](#idempotency-vs-safety-interview-favorite)
- [PUT vs. PATCH — Crucial Distinction](#put-vs-patch--crucial-distinction)
- [Specialized HTTP Methods (HEAD & OPTIONS)](#specialized-http-methods-head--options)
- [Method Characteristics Matrix](#method-characteristics-matrix)
- [REST API Best Practices](#rest-api-best-practices)

---

## Core HTTP Methods Breakdown

HTTP methods (also known as HTTP verbs) specify the intended action to be performed on a given resource identified by a Request-URI.

### 1. `GET`
- **Action:** Retrieves data from the server.
- **Request Body:** No payload body.
- **Usage:** Loading a web page, fetching a user profile (`GET /api/v1/users/42`), searching catalog items.
- **Properties:** Safe and Idempotent. Responses can be cached by browsers and CDNs.

### 2. `POST`
- **Action:** Submits data to the server to create a new resource or process data.
- **Request Body:** Contains payload (JSON, XML, or Form Data).
- **Usage:** Registering a user (`POST /api/v1/users`), placing an order, uploading a file.
- **Properties:** Neither Safe nor Idempotent. Executing a `POST` request twice creates two separate resources.

### 3. `PUT`
- **Action:** Replaces an existing resource entirely or creates it if it does not exist.
- **Request Body:** Contains full resource representation.
- **Usage:** Updating an entire user record (`PUT /api/v1/users/42`).
- **Properties:** Idempotent, but Not Safe.

### 4. `PATCH`
- **Action:** Applies partial modifications to a resource.
- **Request Body:** Contains only the modified fields.
- **Usage:** Changing only a user's email address (`PATCH /api/v1/users/42`).
- **Properties:** Neither Safe nor strictly Idempotent (though often implemented idempotently).

### 5. `DELETE`
- **Action:** Removes a resource from the server.
- **Request Body:** Usually no payload body.
- **Usage:** Deleting an account (`DELETE /api/v1/users/42`).
- **Properties:** Idempotent, but Not Safe.

---

## Idempotency vs. Safety (Interview Favorite)

These two properties are core REST architectural concepts frequently asked in technical interviews.

```
                  ┌─────────────────────────────────────────┐
                  │                 Safe                    │
                  │ (Read-Only, No Server State Changes)    │
                  └────────────────────┬────────────────────┘
                                       │
                                       ▼
                             GET, HEAD, OPTIONS
                                       │
                  ┌────────────────────┴────────────────────┐
                  │              Idempotent                 │
                  │ (N Identical Requests = 1 Request Effect│
                  └────────────────────┬────────────────────┘
                                       │
                                       ▼
                          GET, HEAD, OPTIONS, PUT, DELETE
                                       │
                                       ▼
                                 Non-Idempotent
                                (POST, PATCH*)
```

### 1. Safe Methods
A method is **Safe** if calling it does **not alter the state of the server** (it is a read-only operation).
- **Safe Methods:** `GET`, `HEAD`, `OPTIONS`.
- **Non-Safe Methods:** `POST`, `PUT`, `PATCH`, `DELETE`.

### 2. Idempotent Methods
A method is **Idempotent** if making multiple identical requests has the **exact same effect on the server state** as making a single request.
- **Idempotent Methods:** `GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE`.
  - *Example (`DELETE /users/42`):* Calling `DELETE` once deletes user 42. Calling it 5 more times leaves user 42 deleted; server state does not change further.
- **Non-Idempotent Methods:** `POST`.
  - *Example (`POST /orders`):* Submitting `POST` 5 times creates 5 separate credit card charges / orders.

---

## PUT vs. PATCH — Crucial Distinction

| Feature | `PUT` (Full Replacement) | `PATCH` (Partial Update) |
| :--- | :--- | :--- |
| **Scope of Update** | Replaces the entire resource payload | Updates only specified target fields |
| **Omitted Fields** | Omitted fields are set to `null` or default | Omitted fields remain untouched |
| **Idempotency** | Always Idempotent | Non-Idempotent by default |
| **Payload Size** | Larger (requires full object JSON) | Minimal (only changed key-value pairs) |

---

## Specialized HTTP Methods (HEAD & OPTIONS)

### 1. `HEAD`
- Operates exactly like `GET`, but the server returns **only the response status line and headers** (no response body).
- **Use Case:** Checking if a large file exists (`200 OK` vs `404 Not Found`) or inspecting `Content-Length` / `Last-Modified` headers before initiating a massive download.

### 2. `OPTIONS`
- Requests the communication options/methods supported for a target URI.
- **Use Case:** Used automatically by web browsers during **CORS (Cross-Origin Resource Sharing)** preflight requests to check if an API server permits cross-domain `POST`/`PUT` operations.

---

## Method Characteristics Matrix

| Method | Request Body? | Response Body? | Safe? | Idempotent? | Cacheable? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`GET`** | No | Yes | **Yes** | **Yes** | **Yes** |
| **`POST`** | **Yes** | **Yes** | No | No | Only with explicit headers |
| **`PUT`** | **Yes** | Yes (or `204 No Content`) | No | **Yes** | No |
| **`PATCH`** | **Yes** | Yes | No | No* | No |
| **`DELETE`**| Optional | Optional (`200` or `204`) | No | **Yes** | No |
| **`HEAD`** | No | **No** | **Yes** | **Yes** | **Yes** |
| **`OPTIONS`**| Optional | Optional | **Yes** | **Yes** | No |

---

## REST API Best Practices

1. **Use Nouns for Resource URIs:** Use `/users` or `/orders` instead of verbs like `/getUsers` or `/createOrder`. Let HTTP methods define the action.
2. **Return Correct Status Codes:**
   - `POST /users` $\rightarrow$ `201 Created` with `Location` header.
   - `DELETE /users/42` $\rightarrow$ `204 No Content`.
3. **Respect Method Semantics:** Never perform data mutations inside a `GET` request.
