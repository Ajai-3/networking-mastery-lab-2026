# Load Balancers

## Covered Topics

- [What Problem Load Balancers Solve](#what-problem-load-balancers-solve)
- [How Load Balancing Works (Traffic Distribution)](#how-load-balancing-works-traffic-distribution)
- [Traffic Distribution Strategies (Algorithms)](#traffic-distribution-strategies-algorithms)
- [Health Checks & Automatic Failover](#health-checks--automatic-failover)
- [AWS Load Balancer Types (ALB, NLB, CLB, GLB)](#aws-load-balancer-types-alb-nlb-clb-glb)

---

## What Problem Load Balancers Solve

Relying on a single web server creates two major risks:
1. **Single Point of Failure (SPOF):** If that single server crashes or reboots, your entire application goes offline.
2. **Performance Degradation:** A single server can be overwhelmed during traffic spikes, causing slow response times or `504 Gateway Timeout` errors.

A **Load Balancer** sits in front of a cluster of backend servers, distributing incoming client requests evenly across all healthy instances.

---

## How Load Balancing Works (Traffic Distribution)

```
                            ┌──► Backend Server 1 (10.0.1.10) [Healthy]
                            │
[ Incoming User Traffic ] ──┼──► Backend Server 2 (10.0.1.11) [Healthy]
      (Load Balancer)       │
                            └──X Backend Server 3 (10.0.1.12) [UNHEALTHY - Skipped]
```

### Benefits:
- **High Availability (HA):** If one server fails, the load balancer automatically reroutes traffic to remaining healthy servers.
- **Scalability:** Add or remove backend servers dynamically without changing the public entrypoint IP address.

---

## Traffic Distribution Strategies (Algorithms)

Load balancers use different routing algorithms depending on application requirements:

| Algorithm | Mechanism | Best Use Case |
| :--- | :--- | :--- |
| **Round Robin** | Cycles sequentially through servers in order (Server 1 $\rightarrow$ Server 2 $\rightarrow$ Server 3 $\rightarrow$ Server 1). | Equal capacity servers & stateless workloads |
| **Least Connections** | Forwards new traffic to whichever server currently handles the fewest active open connections. | Long-lived requests (e.g., streaming, database sessions) |
| **IP Hash** | Hashes client's IP address to map them consistently to a specific backend server. | Session stickiness (maintaining local user sessions) |

---

## Health Checks & Automatic Failover

A load balancer continuously monitors backend servers by performing periodic **Health Checks**:

1. **Periodic Probe:** Sends a lightweight request (e.g., `GET /health` or TCP ping on Port 80) every 5 to 30 seconds.
2. **Unhealthy Marking:** If a server fails 3 consecutive health checks (e.g., returns `500 Error` or times out), the load balancer marks it **Unhealthy**.
3. **Automatic Traffic Rerouting:** Instantly stops sending new traffic to the unhealthy server.
4. **Self-Healing:** Once the server recovers and passes consecutive health checks, the load balancer automatically resumes routing traffic to it.

---

## AWS Load Balancer Types (ALB, NLB, CLB, GLB)

In AWS cloud architecture, load balancers map directly to specific OSI layers:

| AWS Load Balancer | OSI Layer | Key Features & Ideal Use Cases |
| :--- | :--- | :--- |
| **ALB** (Application Load Balancer) | **Layer 7 (HTTP/HTTPS)** | Path-based routing (`/api` vs `/static`), host header routing, SSL termination, WebSockets. Best for web apps. |
| **NLB** (Network Load Balancer) | **Layer 4 (TCP/UDP)** | Ultra-high performance, millions of requests/sec, static IP support, ultra-low latency. Best for gaming & financial services. |
| **CLB** (Classic Load Balancer) | **Layer 4 / 7** | Legacy load balancer. (Replaced by ALB/NLB in modern architecture). |
| **GLB** (Gateway Load Balancer) | **Layer 3 (IP)** | Routes traffic through 3rd-party virtual security appliances (firewalls, deep packet inspection). |