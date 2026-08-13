# CIDR

CIDR stands for **Classless Inter-Domain Routing**. It is the way of explaining how many IP addresses are available in a particular subnet.

CIDR is the IP pool.

---

## CIDR Block Anatomy

`192.168.1.0/24` is a CIDR block, and it is made of 2 parts:
- **IP Address (`192.168.1.0`)**: The base network address that marks the start of the IP pool.
- **Prefix Length (`/24`)**: The number after the slash that tells you how many bits are locked for the network, which determines how many total IPs are in the pool ($256$ IPs total).

---

## How CIDR Works: The IP Odometer

The number after the slash (`/`) tells you how many bits are locked. The `0`s show which parts can change and count up.

### CIDR Rules & Range Examples

#### 1. `/24` (256 IPs) $\rightarrow$ `192.168.1.0/24`
- **Locked**: `192.168.1` (First 3 numbers)
- **Changes**: `.0` $\rightarrow$ `.0` to `.255`
- **Range**: `192.168.1.0` (Network) $\rightarrow$ `192.168.1.1` to `.254` (Usable Devices) $\rightarrow$ `192.168.1.255` (Broadcast)

#### 2. `/16` (65,536 IPs) $\rightarrow$ `192.168.0.0/16`
- **Locked**: `192.168` (First 2 numbers)
- **Changes**: `.0.0` $\rightarrow$ `.0.0` to `.255.255`
- **Range**: `192.168.0.0` (Network) $\rightarrow$ `192.168.0.1` ... `192.168.255.254` (Usable) $\rightarrow$ `192.168.255.255` (Broadcast)

#### 3. `/8` (16,777,216 IPs) $\rightarrow$ `10.0.0.0/8`
- **Locked**: `10` (First 1 number)
- **Changes**: `.0.0.0` $\rightarrow$ `.0.0.0` to `.255.255.255`
- **Range**: `10.0.0.0` $\rightarrow$ `10.255.255.255`

#### 4. `/0` (4.2+ Billion IPs - Entire Internet) $\rightarrow$ `0.0.0.0/0`
- **Locked**: None (0 numbers)
- **Changes**: All 4 parts $\rightarrow$ `0.0.0.0` to `255.255.255.255`
- **Range**: `0.0.0.0` $\rightarrow$ `0.0.0.1` ... `1.0.0.0` ... `255.255.255.255`

> **Core Logic**: Smaller `/` number = Fewer locked parts = Bigger IP pool.

---

## Simple Visual Rule

Whatever part of the IP address is filled with `0` in the CIDR base address is the part that is free to change and count up.

### `192.168.1.0/24`
- `192.168.1` $\rightarrow$ Locked (Static)
- `.0` $\rightarrow$ Changes (`.0` to `.255`)

### `192.168.0.0/16`
- `192.168` $\rightarrow$ Locked (Static)
- `.0.0` $\rightarrow$ Changes (`.0.0` to `.255.255`)

### `10.0.0.0/8`
- `10` $\rightarrow$ Locked (Static)
- `.0.0.0` $\rightarrow$ Changes (`.0.0.0` to `.255.255.255`)

### `0.0.0.0/0`
- (Nothing locked) $\rightarrow$ None
- `0.0.0.0` $\rightarrow$ All 4 parts change (`0.0.0.0` to `255.255.255.255`)

> **The Pattern**: The `0`s act as placeholders that show where your IP pool is allowed to grow.

---

## The Two Ways to Use CIDR Notation

### 1. When Defining an IP Pool (Subnet)
- **Rule**: The non-locked part MUST be `0`.
- `131.2.2.5/24` $\rightarrow$ **Incorrect** (You can't name the whole pool using house #5).
- `131.2.2.0/24` $\rightarrow$ **Correct** (This defines the entire pool from `.0` to `.255`).

### 2. When Defining a Specific Device (Host IP)
- **Rule**: The last number is the specific device ID inside that pool.
- `131.2.2.5/24` $\rightarrow$ **Correct** (Means: "This device is #5, and it lives inside the `/24` pool").

---

## How to Calculate CIDR Prefix from Required IP Count

1. **Pick the next total size**: (Always double the numbers: 2, 4, 8, 16, 32, 64, 128, 256)
2. **Subtract from 32**:
   - Need 50 devices? Next size up is 64.
   - Count how many times you double to reach 64 $\rightarrow$ 6 times ($2 \times 2 \times 2 \times 2 \times 2 \times 2 = 64$).
   - $32 - 6 = \mathbf{/26}$

---

## Formula for Total Number of IP Addresses

To find the total number of IP addresses for any prefix, use this simple formula:

$$\text{Total IPs} = 2^{(32 - \text{Prefix})}$$

### Easy Step-by-Step:
1. Subtract the prefix from 32.
2. Multiply 2 by itself that many times.

### Quick Examples:
- **For `/24`**: $32 - 24 = 8 \implies 2^8 =$ **256 IPs**
- **For `/26`**: $32 - 26 = 6 \implies 2^6 =$ **64 IPs**
- **For `/30`**: $32 - 30 = 2 \implies 2^2 =$ **4 IPs**

*(Remember: Subtract 2 from the total to get the usable IPs for your devices!)*

---

## Common IPv4 CIDR Prefixes

Here are common IPv4 CIDR prefixes, split by their pool size:

### Common Subnet Prefixes
- `/32` $\rightarrow$ **1 IP** ($2^0$) — Single device / Host address
- `/30` $\rightarrow$ **4 IPs** ($2^2$) — Point-to-point links (2 usable IPs)
- `/28` $\rightarrow$ **16 IPs** ($2^4$) — Very small subnet (14 usable IPs)
- `/27` $\rightarrow$ **32 IPs** ($2^5$) — Small departmental network (30 usable IPs)
- `/26` $\rightarrow$ **64 IPs** ($2^6$) — Medium subnet (62 usable IPs)
- `/24` $\rightarrow$ **256 IPs** ($2^8$) — Standard office subnet (254 usable IPs)

### Large Network Prefixes
- `/22` $\rightarrow$ **1,024 IPs** ($2^{10}$) — Medium enterprise network
- `/20` $\rightarrow$ **4,096 IPs** ($2^{12}$) — Large corporate site
- `/16` $\rightarrow$ **65,536 IPs** ($2^{16}$) — Large cloud VPC / Enterprise block
- `/8` $\rightarrow$ **16,777,216 IPs** ($2^{24}$) — Major ISP / Global network block

> **Simple Rule**:
> - Smaller number after `/` $\rightarrow$ Bigger IP pool (e.g., `/16` is huge)
> - Bigger number after `/` $\rightarrow$ Smaller IP pool (e.g., `/30` is tiny)