# Subnet

A **Subnet** (short for subnetwork) is a smaller, logically divided network within a larger network (like a single network segment inside an office or home).

Simply put, it is a small unit of a large network. We call it a subnet because it is a part of a larger network.

---

## Public vs Private Subnets

- **Public Subnet**: Uses an **Internet Gateway (IGW)** so internal devices can talk directly to and from the internet (e.g., public web servers).
- **Private Subnet**: Has no direct internet access. Uses a **NAT Gateway** or **Route Table** rules so internal devices can securely send outgoing data without exposing themselves to incoming traffic (e.g., databases).

---

## Subnetting Design Methods: FLSM vs VLSM

- **FLSM (Fixed Length Subnet Mask)**: Uses a single subnet mask to divide a network into equal-sized subnets.
- **VLSM (Variable Length Subnet Mask)**: Uses custom subnet masks via a Route Table to create different-sized subnets and prevent wasted IPs.

### The Cake Analogy for Subnets

Think of **FLSM/VLSM** as *how you cut a cake*, and **Public/Private** as *where you put the pieces*.

#### 1. How You Cut It (Design Method):
- **FLSM**: Cutting the cake into 4 equal-sized slices.
- **VLSM**: Cutting the cake into different-sized slices (a big slice for a busy room, a small slice for a quiet room).

#### 2. Where You Put the Pieces (Accessibility):
- **Put a slice near the front door** $\rightarrow$ **Public Subnet** (has an Internet Gateway for visitors).
- **Put a slice in a locked safe** $\rightarrow$ **Private Subnet** (isolated behind a Route Table / NAT Gateway for secrets).

> **The Logic**: You use VLSM or FLSM first to create the subnet sizes, then you assign an Internet Gateway or NAT Gateway to make each created subnet Public or Private.

![Subnet Diagram](../image/subnets.png)

**Subnetting** is the exact term for taking a large network and dividing it into smaller, separate pieces (subnets), which can then be designated as public or private.

---

## Key Networking Components

- **Route Table**: The traffic rulebook or map for a subnet. It contains set rules (called routes) that determine where network traffic from your subnet is directed.
- **Internet Gateway (IGW)**: A two-way door connecting your Public Subnet directly to the internet. Traffic can freely flow in from the internet and out to the internet.
- **NAT Gateway (Network Address Translation)**: A one-way valve for your Private Subnet. Internal devices can send requests out to the internet (for updates/downloads), but external internet traffic cannot initiate a connection in.

---

## Advantages & Disadvantages of Subnetting

### Advantages
1. **Security**: Enhances network protection by separating sensitive assets.
2. **Privacy**: Keeps internal communications local and private.
3. **Isolation**: Confines network issues and broadcast traffic to single segments.

### Disadvantages
1. **Complexity**: Managing multiple route tables and gateways is harder to set up and maintain.
2. **Wasted IPs**: Every subnet reserves set addresses for system use, leaving fewer usable IPs.
3. **Higher Cost**: Cloud NAT Gateways and extra physical hardware increase overall expenses.
4. **Extra Latency**: Data traveling between subnets must cross a router, adding minor delays.
5. **Harder Debugging**: Finding connection bugs requires checking multiple firewalls and routes.
