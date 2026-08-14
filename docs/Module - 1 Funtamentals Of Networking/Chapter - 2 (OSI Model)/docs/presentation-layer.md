# Layer 6: Presentation Layer

## Overview

The Presentation Layer receives data from the Application Layer. This data is originally in the form of characters and numbers. The Presentation Layer processes this data to ensure it is in a readable and secure format before transmission across the network.

---

## Basic Functions

The Presentation Layer performs three basic functions:

### 1. Translation
* Converts characters and numbers into a machine-understandable binary format.
* **Example:** Conversion of ASCII code to EBCDIC code.

### 2. Data Compression
* Reduces the number of bits used to represent the original data before transmission.
* Compression can be **Lossy** or **Lossless**.
* **Benefits:** Reduces file size and storage space, allowing the destination to receive data in significantly less time (faster data transmission).
* **Use Case:** Crucial for real-time video and audio streaming.

### 3. Encryption & Decryption
* Protects data integrity and security before transmission.
* **Sender Side:** Data is encrypted into a secure format.
* **Receiver Side:** Data is decrypted back into readable form.
* **Protocol Used:** **SSL** (Secure Sockets Layer) protocol is used at the Presentation Layer for encryption and decryption.

---

## Summary

The Presentation Layer is responsible for **Translation**, **Compression**, and **Encryption / Decryption** of data passing between the Application Layer and lower layers.
