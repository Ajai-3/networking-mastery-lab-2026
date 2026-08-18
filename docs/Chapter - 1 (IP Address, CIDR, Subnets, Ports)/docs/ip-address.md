# IP Address

IP Address stands for **Internet Protocol Address**. An IP address is used to identify a device on a network.

- **Public IP**: Identifies your network on the global internet.
- **Private IP**: Identifies a specific device inside a local network (like your home Wi-Fi), even if there is no internet connection.

### Types of IP Addresses

1. **IPv4** (e.g., `192.168.1.1`)
2. **IPv6** (e.g., `2001:0db8:85a3::8a2e:0370:7334`)

### IPv4 vs IPv6 Comparison

| Feature | IPv4 | IPv6 |
| :--- | :--- | :--- |
| **Address Length** | 32-bit numerical address | 128-bit alphanumeric address |
| **Address Format** | Decimal separated by dots (e.g., `192.168.1.1`) | Hexadecimal separated by colons (e.g., `2001:0db8:85a3::8a2e:0370:7334`) |
| **Total Address Pool** | ~4.3 billion addresses | ~340 undecillion addresses (virtually unlimited) |
| **Configuration** | Configured manually or automatically via DHCP | Supports auto-configuration (SLAAC) without needing a DHCP server |
| **Security** | Security (IPsec) is optional | Security (IPsec) is built directly into the standard |
| **Header Size** | Variable length (20 to 60 bytes) | Fixed length (40 bytes) for faster router processing |
| **Notation** | Numbers only (0 to 255) | Numbers (0-9) and letters (a-f) |

---

## IPv4 Structure

Example: `162.21.1.4`

In IPv4, we can see 4 blocks and each number can vary from **0 to 255**:

$$0\text{--}255 . 0\text{--}255 . 0\text{--}255 . 0\text{--}255$$

### Why is the limit 0 to 255? Why can't it be another number like 333 or 563?

Computers cannot understand decimal numbers; they understand **only bits (0s and 1s)**.

Each number represents **1 byte (8 bits)**, giving $4 \text{ bytes} \times 8 \text{ bits} = 32 \text{ bits}$ total. This standard is unchangeable in IPv4.

Therefore, an IP like `600.400.4.642` is **impossible**. Every octet can only represent values between **0 and 255**.

![IPv4 Structure](../image/ipv4.png)

---

## Conversion Example: `172.32.16.1` to Binary Format

**Dotted Binary Format**: `10101100.00100000.00010000.00000001`

### Binary Breakdown:
- **172** = $128 + 32 + 8 + 4 = \mathbf{10101100}$
- **32** = $32 = \mathbf{00100000}$
- **16** = $16 = \mathbf{00010000}$
- **1** = $1 = \mathbf{00000001}$

### Bit Values (8 Bits per Octet):
- Bit 8: $2^7 = 128$
- Bit 7: $2^6 = 64$
- Bit 6: $2^5 = 32$
- Bit 5: $2^4 = 16$
- Bit 4: $2^3 = 8$
- Bit 3: $2^2 = 4$
- Bit 2: $2^1 = 2$
- Bit 1: $2^0 = 1$

---

## Digital Storage Units Reference

| Unit | Symbol | Exact Equivalent | Real-World Context |
| :--- | :--- | :--- | :--- |
| **Bit** | b | 1 single binary digit (0 or 1) | The smallest unit of digital data |
| **Byte** | B | 8 bits | Stores 1 single text character (e.g., 'A') |
| **Kilobyte** | KB | 1,024 Bytes ($2^{10}$) | A plain text file (~1 page) |
| **Megabyte** | MB | 1,024 KB ($2^{20}$) | A high-quality MP3 audio file (~3–5 MB) |
| **Gigabyte** | GB | 1,024 MB ($2^{30}$) | A full-length HD movie (~2–4 GB) |
| **Terabyte** | TB | 1,024 GB ($2^{40}$) | Typical modern external hard drive |
| **Petabyte** | PB | 1,024 TB ($2^{50}$) | Data processed by huge server farms daily |
| **Exabyte** | EB | 1,024 PB ($2^{60}$) | Global internet traffic scale |
