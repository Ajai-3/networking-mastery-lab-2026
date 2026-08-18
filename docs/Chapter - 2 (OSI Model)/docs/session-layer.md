# Layer 5: Session Layer

## Overview

The Session Layer helps in setting up, managing, and terminating connections (sessions) between local and remote applications, enabling the sending and receiving of data.

> **Analogy:** Think of planning a party where you hire helpers to ensure activities run smoothly—setting up, assisting during the event, cleaning up, and closing the party. Similarly, the Session Layer coordinates setting up, maintaining, and closing network sessions.

To accomplish its tasks, the Session Layer uses helper mechanisms known as **APIs** (Application Programming Interfaces).
* **Example API:** **NetBIOS** (Network Basic Input/Output System), which allows applications on different computers to communicate with each other.

> [!NOTE]
> Modern web browsers perform the combined functions of the Session, Presentation, and Application layers.

---

## Key Functions

The Session Layer performs three primary functions:

### 1. Authentication
* Verifies identity: **"Who you are?"**
* Just before establishing a session/connection with a server, the server authenticates the user using a username and password.
* Once credentials match, a session is successfully established between your computer and the server for uploading or downloading files.

### 2. Authorization
* Checks permissions: **"Do you have access?"**
* After authentication, the server checks if you have permission to access the requested file or resource.
* If unauthorized, the server returns an error message: *"You are not authorized to access this page"*.

### 3. Session Management
* Keeps track of data packets belonging to different files downloaded simultaneously.
* **Example:** A single web page contains multiple text files and images stored on a web server. When requested, the browser opens separate sessions to download each text and image file.
* The Session Layer tracks which data packet belongs to which file (text vs. image) and ensures packets reach their correct target (e.g., web browser).

---

## Summary

The Session Layer is responsible for **Session Management**, **Authentication**, and **Authorization**.
