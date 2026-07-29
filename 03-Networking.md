# Production Networking, TCP/IP, DNS, Firewalls & Cloud Networking Masterclass (0–3 YOE)

---

## About This Guide

This guide is an enterprise-grade masterclass on computer networking, OSI and TCP/IP protocol stacks, IP addressing, CIDR subnetting, DNS architecture, HTTP/HTTPS and TLS encryption, load balancing, firewalls, Linux network CLI tools, AWS cloud networking, and production network troubleshooting.

Designed specifically for candidates with 0–3 years of experience preparing for DevOps, SRE, Cloud, and Platform Engineering interviews, this module provides deep conceptual mechanics, ASCII/Mermaid network diagrams, copy-paste executable terminal diagnostic commands, production configuration manifests, hands-on lab exercises, and detailed interview question solutions.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Master Network Models & Packet Mechanics**: Understand every layer of the OSI 7-Layer and TCP/IP 4-Layer models, encapsulation/decapsulation headers, MTU fragmentation, and the TCP 3-Way Handshake / 4-Way Teardown.
- **Calculate Subnets & Plan IPAM**: Perform rapid binary/decimal CIDR calculations (`/24`, `/16`, `/28`), understand public vs private IP spaces (RFC 1918), NAT/PAT translation, and gateway routing.
- **Troubleshoot DNS Architectures**: Understand recursive vs authoritative DNS resolution, TTL caching, records (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `PTR`, `SRV`, `NS`), and diagnose lookup latency using `dig` and `nslookup`.
- **Architect Layer 4 & Layer 7 Load Balancing**: Configure reverse proxies (NGINX, HAProxy, Traefik) and AWS Load Balancers (ALB, NLB) with sticky sessions, health check probes, and TLS termination.
- **Harden Systems with Firewalls & Security Groups**: Implement packet filtering using `iptables`, `nftables`, `ufw`, AWS Security Groups (stateful), and Network ACLs (stateless).
- **Diagnose Production Outages**: Debug HTTP 502 Bad Gateway, HTTP 503 Service Unavailable, HTTP 504 Gateway Timeout, TLS certificate expiry, packet loss, and high network latency.
- **Excel in Technical & Scenario Interviews**: Answer 150+ structured interview questions across Beginner, Intermediate, Advanced, and Scenario categories with senior-level precision.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Concepts](#concepts)
3. [Deep Explanation](#deep-explanation)
4. [Architecture](#architecture)
5. [Workflow](#workflow)
6. [Diagrams](#diagrams)
7. [Real World Examples](#real-world-examples)
8. [Production Examples](#production-examples)
9. [Commands](#commands)
10. [Configuration Examples](#configuration-examples)
11. [Hands-on Labs](#hands-on-labs)
12. [Common Mistakes](#common-mistakes)
13. [Best Practices](#best-practices)
14. [Troubleshooting Guide](#troubleshooting-guide)
15. [Frequently Asked Questions](#frequently-asked-questions)
16. [Interview Questions](#interview-questions)
    - [Beginner Questions](#beginner-questions)
    - [Intermediate Questions](#intermediate-questions)
    - [Advanced Questions](#advanced-questions)
    - [Scenario-Based Questions](#scenario-based-questions)
17. [HR Perspective](#hr-perspective)
18. [Cheat Sheet](#cheat-sheet)
19. [Quick Revision](#quick-revision)
20. [Summary](#summary)
21. [Additional Resources](#additional-resources)

---

## Introduction

Networking is the backbone of cloud engineering and modern microservices architecture. In a world dominated by distributed systems, Kubernetes clusters, and multi-region cloud deployments, every application interaction is a network event.

```text
+-----------------------------------------------------------------------+
|                    THE MODERN CLOUD NETWORK STACK                     |
+-----------------------------------------------------------------------+
| Layer 7: Application | HTTP/2, gRPC, TLS 1.3, DNS, SSH, WebSockets  |
+----------------------+------------------------------------------------+
| Layer 4: Transport   | TCP (Reliable Streams), UDP (Low-Latency Datagrams)|
+----------------------+------------------------------------------------+
| Layer 3: Network     | IPv4 / IPv6, ICMP, IP Routing Tables, BGP     |
+----------------------+------------------------------------------------+
| Layer 2: Data Link   | Ethernet, Virtual MAC, VXLAN (K8s CNI Overlay) |
+-----------------------------------------------------------------------+
```

When a microservice fails in production, the root cause is rarely an application syntax error; it is overwhelmingly a network issue—a DNS timeout, a misconfigured security group, a closed firewall port, a TLS handshake failure, or an exhausted socket pool.

---

## Concepts

### 1. Network Topologies & Architectural Models

- **LAN (Local Area Network)**: High-speed, low-latency network connecting devices within a single location (e.g. cloud VPC subnet or datacenter rack).
- **WAN (Wide Area Network)**: Geographically distributed network spanning regions, cities, or continents (e.g. the Internet or AWS Direct Connect).
- **Client-Server Architecture**: Centralized model where client nodes request resources and server nodes process and return responses (e.g., Browser to Web Server, Microservice to Database).
- **Peer-to-Peer (P2P) Architecture**: Decentralized model where nodes act as both clients and servers (e.g., BitTorrent, IPFS, Kubernetes node-to-node pod networking).

---

### 2. The OSI 7-Layer Model vs. TCP/IP Model

```text
OSI 7-LAYER MODEL                       TCP/IP 4-LAYER MODEL
+--------------------+                 +--------------------+
| 7. Application     |                 |                    |
| 6. Presentation    | ──────────────> | 4. Application     |
| 5. Session         |                 |                    |
+--------------------+                 +--------------------+
| 4. Transport       | ──────────────> | 3. Transport       |
+--------------------+                 +--------------------+
| 3. Network         | ──────────────> | 2. Internet        |
+--------------------+                 +--------------------+
| 2. Data Link       | ──────────────> | 1. Network Access  |
| 1. Physical        |                 | (Link Layer)       |
+--------------------+                 +--------------------+
```

#### OSI Layers Detailed:

| Layer | Name | Primary Responsibilities | Data Unit | Protocols & Standards | Hardware Devices |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **L7** | **Application** | Interface for end-user applications & network services | Data | HTTP/HTTPS, DNS, SSH, SMTP, gRPC | API Gateways, Reverse Proxies |
| **L6** | **Presentation** | Data formatting, serialization, encryption, compression | Data | TLS/SSL, JSON, XML, GZIP, Base64 | Encryption Acceleration Cards |
| **L5** | **Session** | Establish, manage, and terminate application sessions | Data | NetBIOS, RPC, SOCKS, TLS Session Resumption | Session State Brokers |
| **L4** | **Transport** | End-to-end connection reliability, flow control, port multiplexing | Segment (TCP) / Datagram (UDP) | TCP, UDP, QUIC | L4 Load Balancers (AWS NLB, HAProxy) |
| **L3** | **Network** | Logical host addressing, packet routing across networks | Packet | IPv4, IPv6, ICMP, IPsec, BGP | Routers, Layer 3 Switches |
| **L2** | **Data Link** | Physical MAC addressing, error detection, framing | Frame | Ethernet, ARP, VLAN (802.1Q), VXLAN | Switches, Network Interface Cards (NIC) |
| **L1** | **Physical** | Transmission of raw unstructured bitstreams over medium | Bit | Fiber Optic, Cat6 Ethernet, Electrical Signals | Network Cables, Repeaters, Transceivers |

> [!TIP]
> **Memory Trick to Remember OSI Layers (Bottom to Top)**:
> **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way
> (**P**hysical, **D**ata Link, **N**etwork, **T**ransport, **S**ession, **P**resentation, **A**pplication).

---

## Deep Explanation

### 1. Packet Encapsulation & Decapsulation Mechanics

When an application sends data over the network, it passes down the protocol stack, adding headers at each layer (**Encapsulation**). Upon arrival at the destination, the process reverses (**Decapsulation**):

```text
[ Application Data ]                                          (User Payload)
        │
        ▼
+---------------------+-------------------------------+
| TCP Header (Port)   | Application Data              |       (L4 Segment)
+---------------------+-------------------------------+
        │
        ▼
+---------------------+--------------------+----------+
| IP Header (IP Addr) | TCP Header         | App Data |       (L3 Packet)
+---------------------+--------------------+----------+
        │
        ▼
+---------------------+--------------------+----------+----------+
| Ethernet (MAC Addr) | IP Header          | TCP/App  | Frame FCS| (L2 Frame)
+---------------------+--------------------+----------+----------+
```

---

### 2. IP Addressing & CIDR Subnetting Deep Dive

#### IPv4 Structure & Classes
An IPv4 address is a 32-bit binary number represented as four 8-bit octets separated by dots (e.g. `192.168.1.1`).

- **RFC 1918 Private IP Ranges** (Non-routable on the public Internet):
  - `10.0.0.0` – `10.255.255.255` (`10.0.0.0/8`) — 16.7 Million IPs (Enterprise Networks / AWS VPCs)
  - `172.16.0.0` – `172.31.255.255` (`172.16.0.0/12`) — 1.04 Million IPs (Docker Bridge / K8s Networks)
  - `192.168.0.0` – `192.168.255.255` (`192.168.0.0/16`) — 65,536 IPs (Home / Office Networks)

#### CIDR (Classless Inter-Domain Routing) Notation Cheat Sheet

| CIDR Prefix | Subnet Mask | Total IPs | Usable IPs (Cloud VPC) | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| `/32` | `255.255.255.255` | 1 | 1 | Single Host / Bastion Firewall Rule |
| `/28` | `255.255.255.240` | 16 | 11 | Small Microservice Subnet |
| `/24` | `255.255.255.0` | 256 | 251 | Standard K8s Node / Application Subnet |
| `/20` | `255.255.240.0` | 4,096 | 4,091 | Large Cloud Availability Zone Subnet |
| `/16` | `255.255.0.0` | 65,536 | 65,531 | Standard AWS VPC / Datacenter CIDR |

> [!NOTE]
> **Production Cloud Note**: AWS reserves **5 IP addresses** in every subnet (Network Address `.0`, VPC Router `.1`, DNS Server `.2`, Future Use `.3`, and Broadcast Address `.255`).

---

### 3. DNS Architecture & Iterative vs. Recursive Resolution

Domain Name System (DNS) translates human-readable domain names (`api.example.com`) into IP addresses (`192.0.2.1`).

```text
[Client Application] ──> 1. Query api.example.com ──> [Local Recursive Resolver]
                                                            │
  +---------------------------------------------------------+
  │
  ├──> 2. Query Root Server (.) ─────────────> Returns TLD Server IP (.com)
  ├──> 3. Query TLD Server (.com) ───────────> Returns Authoritative NS IP
  └──> 4. Query Authoritative Server ─────────> Returns IP 192.0.2.1 (A Record)
                                                            │
[Client Application] <── 5. Cache & Return IP <──────────────┘
```

#### Essential DNS Record Types:
- **`A` Record**: Maps domain name to an IPv4 address (`api.example.com -> 192.0.2.1`).
- **`AAAA` Record**: Maps domain name to an IPv6 address (`api.example.com -> 2001:db8::1`).
- **`CNAME` (Canonical Name)**: Alias pointing one domain name to another domain name (`www.example.com -> example.com`).
- **`MX` (Mail Exchange)**: Specifies mail servers responsible for accepting email on behalf of the domain.
- **`TXT`**: Stores arbitrary text data (used for SPF, DKIM, DMARC email authentication & domain verification).
- **`PTR` (Pointer Record)**: Reverse DNS mapping from IP address to domain name (used for anti-spam verification).
- **`NS` (Name Server)**: Delegates a DNS zone to authoritative name servers (e.g. `ns-1.awsdns.com`).

---

### 4. HTTP/HTTPS, TLS 1.3 & Reverse Proxying

#### HTTP Status Code Quick Reference Matrix

| Code Range | Category | Common Status Codes | Meaning in Production |
| :--- | :--- | :--- | :--- |
| **2xx** | **Success** | `200 OK`, `201 Created`, `204 No Content` | Request succeeded cleanly |
| **3xx** | **Redirection** | `301 Moved Permanently`, `302 Found`, `304 Not Modified` | Resource location moved / served from client cache |
| **4xx** | **Client Error** | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` | Client sent invalid request, missing auth, or bad URL |
| **5xx** | **Server Error** | `500 Internal Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout` | Backend app crashed, unroutable proxy, or timed out |

#### TLS 1.3 Handshake Sequence (1-RTT)

```text
Client                                                               Server
  │                                                                    │
  │ ─── 1. ClientHello (Cipher Suites, Key Share, SNI) ──────────────> │
  │                                                                    │
  │ <── 2. ServerHello (Selected Cipher, Key Share, Certificate, EncryptedExtensions, Finished) ──
  │                                                                    │
  [Derive Symmetric Keys]                                   [Derive Symmetric Keys]
  │                                                                    │
  │ ─── 3. Finished (Encrypted Application Data) ────────────────────> │
  │                                                                    │
```

---

## Architecture

### Enterprise Cloud VPC Architecture (AWS VPC)

```text
+-------------------------------------------------------------------------------------------------+
| AWS Cloud Region (us-east-1)                                                                    |
| AWS VPC (10.0.0.0/16)                                                                           |
|                                                                                                 |
|  +-------------------------------------+       +-------------------------------------+          |
|  | Availability Zone A (us-east-1a)   |       | Availability Zone B (us-east-1b)   |          |
|  |                                     |       |                                     |          |
|  |  [Public Subnet: 10.0.1.0/24]       |       |  [Public Subnet: 10.0.2.0/24]       |          |
|  |  - NAT Gateway A (Static EIP)       |       |  - Internet Gateway Route           |          |
|  |  - Application Load Balancer (ALB)  |       |  - Application Load Balancer (ALB)  |          |
|  +------------------┬------------------+       +------------------┬------------------+          |
|                     │                                             │                             |
|                     ▼                                             ▼                             |
|  +-------------------------------------+       +-------------------------------------+          |
|  | Private Subnet: 10.0.11.0/24       |       | Private Subnet: 10.0.12.0/24       |          |
|  | - Kubernetes Worker Nodes (EKS)     |       | - Kubernetes Worker Nodes (EKS)     |          |
|  | - App Pods (Security Group: App-SG)  |       | - App Pods (Security Group: App-SG)  |          |
|  +------------------┬------------------+       +------------------┬------------------+          |
|                     │                                             │                             |
|                     ▼                                             ▼                             |
|  +-------------------------------------+       +-------------------------------------+          |
|  | Isolated DB Subnet: 10.0.21.0/24   |       | Isolated DB Subnet: 10.0.22.0/24    |          |
|  | - RDS PostgreSQL Primary            |       | - RDS PostgreSQL Multi-AZ Standby   |          |
|  +-------------------------------------+       +-------------------------------------+          |
+-------------------------------------------------------------------------------------------------+
```

---

## Workflow

### 1. TCP 3-Way Handshake & 4-Way Teardown Workflow

```text
TCP 3-WAY HANDSHAKE (Connection Establishment)
Client                                                             Server
  │ ─── 1. SYN (Seq = x) ────────────────────────────────────────> │ (State: LISTEN)
  │ <── 2. SYN-ACK (Seq = y, Ack = x + 1) ───────────────────────  │ (State: SYN-RECEIVED)
  │ ─── 3. ACK (Seq = x + 1, Ack = y + 1) ───────────────────────> │ (State: ESTABLISHED)

TCP 4-WAY TEARDOWN (Connection Termination)
Client                                                             Server
  │ ─── 1. FIN (Seq = a) ────────────────────────────────────────> │ (State: CLOSE_WAIT)
  │ <── 2. ACK (Ack = a + 1) ────────────────────────────────────  │
  │ <── 3. FIN (Seq = b) ────────────────────────────────────────  │ (State: LAST_ACK)
  │ ─── 4. ACK (Ack = b + 1) ────────────────────────────────────> │ (State: CLOSED)
```

---

## Diagrams

### Layer 4 vs. Layer 7 Load Balancing Architecture

```mermaid
graph TD
    Client[End User Web Browser] -->|HTTP / HTTPS Request| L7[Layer 7 Load Balancer - AWS ALB / NGINX]
    Client -->|Raw TCP / UDP Traffic| L4[Layer 4 Load Balancer - AWS NLB / HAProxy]

    subgraph Layer 7 Routing Logic
        L7 -->|Inspects URL: /api/v1| AppAPI[API Microservice Pods]
        L7 -->|Inspects Header: Host: static.com| StaticS3[S3 Static Asset Bucket]
        L7 -->|TLS Termination & HTTP Header Injection| SecurityWAF[AWS WAF / Security Rules]
    end

    subgraph Layer 4 Routing Logic
        L4 -->|Routes based on IP:Port only| DBCluster[Database Cluster TCP 5432]
        L4 -->|Ultra High Throughput / Zero Overhead| GamingUDP[UDP Game Server Stream]
    end
```

---

## Real World Examples

### Real-World Example 1: Debugging HTTP 502 Bad Gateway on Kubernetes Ingress

**Scenario**: End users report HTTP 502 Bad Gateway when accessing `https://app.example.com`.

**Root Cause Analysis**:
1. An HTTP 502 indicates that NGINX Ingress Controller (the reverse proxy) successfully received the request, but failed to establish or maintain a TCP connection to the upstream application pod.
2. Checking Ingress Controller logs:
   ```bash
   kubectl logs -n ingress-nginx deployment/ingress-nginx-controller --tail=100
   ```
   Log snippet: `connect() failed (111: Connection refused) while connecting to upstream, client: 10.0.1.5, server: app.example.com, request: "GET /api/v1/users HTTP/1.1", upstream: "http://10.244.2.45:8080/api/v1/users"`.
3. Checking target application pod: Pod IP `10.244.2.45` was running, but the application was listening on port **3000**, while the Kubernetes Service manifest specified targetPort **8080**.
4. Resolution: Updated Kubernetes Service manifest `targetPort: 3000` to match application binding port.

---

### Real-World Example 2: Resolving DNS Resolution Failures inside Docker Containers

**Scenario**: A Docker container running inside an AWS EC2 instance fails to connect to AWS S3, throwing `getaddrinfo EAI_AGAIN s3.us-east-1.amazonaws.com`.

**Root Cause Analysis**:
1. `EAI_AGAIN` indicates a temporary DNS lookup timeout.
2. Executed `docker exec -it app-container cat /etc/resolv.conf` to check container DNS settings.
3. The container's `/etc/resolv.conf` contained `nameserver 127.0.0.53` (Ubuntu systemd-resolved stub), which was inaccessible from inside the isolated container network namespace.
4. Resolution: Configured Docker daemon `/etc/docker/daemon.json` with explicit fallback DNS servers: `{"dns": ["10.0.0.2", "8.8.8.8"]}` and restarted Docker.

---

## Production Examples

### 1. Enterprise Hardened NGINX Reverse Proxy Configuration (`/etc/nginx/conf.d/app.conf`)

```nginx
# ==============================================================================
# Enterprise NGINX Reverse Proxy Configuration with TLS 1.3 & Hardened Headers
# File: /etc/nginx/conf.d/app.conf
# ==============================================================================

upstream backend_nodes {
    zone backend_service 64k;
    least_conn;
    server 10.0.11.45:8080 max_fails=3 fail_timeout=10s;
    server 10.0.12.89:8080 max_fails=3 fail_timeout=10s;
    keepalive 32;
}

server {
    listen 80;
    server_name api.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.example.com;

    # SSL TLS Hardening
    ssl_certificate /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;

    # Security Headers
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Proxy Pass Handling
    location / {
        proxy_pass http://backend_nodes;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 5s;
        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
    }
}
```

---

### 2. Production AWS Security Group Provisioning via Terraform (`security_groups.tf`)

```hcl
# ==============================================================================
# Production AWS Security Group for Application Load Balancer & Kubernetes Worker
# File: security_groups.tf
# ==============================================================================

resource "aws_security_group" "alb_sg" {
  name        = "prod-alb-security-group"
  description = "Allow inbound HTTPS traffic from Internet to ALB"
  vpc_id      = aws_vpc.main.id

  ingress {
    description      = "Allow HTTPS from anywhere"
    from_port        = 443
    to_port          = 443
    protocol         = "tcp"
    cidr_blocks      = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }

  egress {
    description = "Allow all outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Environment = "production"
    ManagedBy   = "terraform"
  }
}

resource "aws_security_group" "app_sg" {
  name        = "prod-app-pod-security-group"
  description = "Allow inbound traffic ONLY from ALB SG to Application Nodes"
  vpc_id      = aws_vpc.main.id

  ingress {
    description     = "Allow TCP 8080 from ALB SG"
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.alb_sg.id]
  }

  egress {
    description = "Allow outbound Internet access via NAT Gateway"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Environment = "production"
    ManagedBy   = "terraform"
  }
}
```

---

## Commands

### 20+ Essential Linux Networking CLI Diagnostics

```bash
# 1. Test ICMP network reachability and packet loss
ping -c 4 8.8.8.8

# 2. Trace network route path hops to destination
traceroute api.example.com

# 3. Combined ping and traceroute real-time network path diagnostic tool
mtr --report api.example.com

# 4. Display all active listening sockets with process PIDs
ss -tulpn

# 5. Display IP address configuration for all interfaces
ip addr show

# 6. Display IP routing table rules
ip route show

# 7. Perform detailed DNS lookup with execution trace
dig +trace api.example.com

# 8. Query DNS TXT records for SPF/DKIM verification
dig TXT example.com +short

# 9. Test TCP socket connectivity to target host and port
nc -zv 10.0.1.45 5432

# 10. Display HTTP response headers and SSL handshake details
curl -Iv https://api.example.com

# 11. Measure HTTP response timing metrics (DNS, TCP, TLS, TTFB)
curl -w "DNS: %{time_namelookup}s | Connect: %{time_connect}s | TLS: %{time_appconnect}s | TTFB: %{time_starttransfer}s | Total: %{time_total}s\n" -o /dev/null -s https://api.example.com

# 12. Capture raw network packets on interface eth0 for port 443
sudo tcpdump -i eth0 -n port 443 -w capture.pcap

# 13. Read and analyze saved packet capture file
sudo tcpdump -r capture.pcap -nn -A | head -n 30

# 14. Scan target IP for open listening ports
sudo nmap -sS -p 1-1000 10.0.1.45

# 15. Inspect ARP cache IP to MAC address mappings
ip neighbor show

# 16. Display network interface socket buffer statistics
netstat -s

# 17. Display system open files associated with network sockets
lsof -i -P -n

# 18. Inspect active iptables packet filtering rules
sudo iptables -L -n -v --line-numbers

# 19. Inspect active ufw firewall status
sudo ufw status verbose

# 20. Trace network path discovering Path MTU sizes
tracepath 8.8.8.8
```

---

## Configuration Examples

### iptables Firewall Rule Script (`/usr/local/bin/setup_firewall.sh`)

```bash
#!/usr/bin/env bash
# ==============================================================================
# Production Hardened iptables Packet Filter Ruleset
# Path: /usr/local/bin/setup_firewall.sh
# ==============================================================================

set -euo pipefail

# 1. Flush existing rules and reset counters
iptables -F
iptables -X
iptables -Z

# 2. Set Default Policies (Drop all incoming by default)
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# 3. Allow Loopback Traffic
iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT

# 4. Allow Established and Related Incoming Connections
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 5. Allow SSH (Port 22) from trusted admin subnet only
iptables -A INPUT -p tcp -s 192.168.1.0/24 --dport 22 -m conntrack --ctstate NEW -j ACCEPT

# 6. Allow Web Traffic (Ports 80 & 443) from anywhere
iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT

# 7. Drop Invalid Packets
iptables -A INPUT -m conntrack --ctstate INVALID -j DROP

# Save iptables rules
iptables-save > /etc/iptables/rules.v4
echo "iptables rules applied and saved successfully."
```

---

## Hands-on Labs

### Lab 3.1: Capturing and Analyzing TCP 3-Way Handshake with `tcpdump` and `curl`

#### Objective
Capture raw network packets during an HTTPS request, isolate the TCP 3-Way Handshake (SYN, SYN-ACK, ACK), and inspect socket state transitions.

#### Prerequisites
- POSIX terminal session with `tcpdump` and `curl` installed.
- Root or `sudo` access.

#### Estimated Time
- 15 Minutes

#### Steps

1. Open Terminal 1 and start packet capture filtering for `google.com` (IP `142.250.190.46` or port 443):
   ```bash
   sudo tcpdump -i any -n "tcp port 443" -c 10
   ```

2. Open Terminal 2 and issue a single curl request:
   ```bash
   curl -I https://www.google.com
   ```

3. Observe the output in Terminal 1.

#### Expected Output
```text
10:20:01.102938 IP 192.168.1.15.54820 > 142.250.190.46.443: Flags [S], seq 38291048, win 64240...
10:20:01.124910 IP 142.250.190.46.443 > 192.168.1.15.54820: Flags [S.], seq 91820491, ack 38291049, win 65535...
10:20:01.125012 IP 192.168.1.15.54820 > 142.250.190.46.443: Flags [.], ack 91820492, win 502...
```

#### Verification
Confirm the 3 flags: `[S]` (SYN), `[S.]` (SYN-ACK), and `[.]` (ACK).

#### Cleanup
```bash
# No cleanup required.
```

---

## Common Mistakes

Here are the top 5 networking mistakes made by junior DevOps candidates:

1. **Confusing Security Groups (Stateful) and Network ACLs (Stateless)**: Forgetting that NACLs require explicit outbound rules for ephemeral return ports (`1024-65535`).
2. **Hardcoding IP Addresses Instead of Using DNS Hostnames**: Hardcoding IPs breaks auto-scaling, container rescheduling, and disaster recovery migrations.
3. **Overlapping CIDR Blocks in VPC Peering**: Attempting to peer two VPCs with overlapping IP spaces (e.g. both using `10.0.0.0/16`), which prevents IP routing.
4. **Ignoring Subnet Route Table Associations**: Creating a private subnet but forgetting to associate it with a route table pointing `0.0.0.0/0` to a NAT Gateway.
5. **Misinterpreting HTTP Status Codes**: Blaming the application developers for an HTTP 504 Gateway Timeout when the root cause is a database security group blocking port 5432.

---

## Best Practices

1. **Adopt Zero Trust Security Architecture**: Restrict ingress and egress security group rules to explicit IP CIDRs and minimum required port ranges.
2. **Use Layer 7 TLS Termination at Load Balancers**: Terminate TLS at the ALB/Ingress level to offload CPU-intensive cryptographic operations from application containers.
3. **Implement Distributed Health Probes**: Configure both Liveness (`/healthz`) and Readiness (`/ready`) HTTP probes for all load-balanced endpoints.
4. **Enable VPC Flow Logs**: Stream VPC Flow Logs to S3 or CloudWatch for auditing dropped network packets and security investigations.
5. **Standardize IPAM Across Cloud Environments**: Maintain a centralized IP Address Management (IPAM) registry to avoid overlapping subnets across Dev, Staging, and Production cloud accounts.

---

## Troubleshooting Guide

### 1. Problem: HTTP 504 Gateway Timeout

- **Symptoms**: End users receive HTTP 504 status code; application frontend times out after 60 seconds.
- **Root Cause**: The reverse proxy (ALB / NGINX) reached its timeout waiting for a response from the upstream application server.
- **Diagnosis**:
  1. Test backend connectivity directly from proxy server:
     ```bash
     curl -v http://10.0.11.45:8080/health
     ```
  2. If connection times out, verify backend application CPU usage and database connection pool saturation.
  3. Inspect security group rules to ensure port 8080 is open between ALB and backend.
- **Fix**: Increase proxy read timeout if processing long batch jobs, or optimize slow database queries in application code.

---

### 2. Problem: DNS Lookup Failure (`NXDOMAIN` / `SERVFAIL`)

- **Symptoms**: Application logs show `Could not resolve host: db.internal.example.com`.
- **Root Cause**: DNS record missing (`NXDOMAIN`), authoritative name server unreachable (`SERVFAIL`), or local `/etc/resolv.conf` pointing to unreachable resolver.
- **Diagnosis**:
  1. Test iterative trace:
     ```bash
     dig +trace db.internal.example.com
     ```
  2. Query specific local recursive resolver:
     ```bash
     dig @10.0.0.2 db.internal.example.com
     ```
- **Fix**: Update DNS zone file on authoritative server or fix resolver IP in `/etc/resolv.conf`.

---

## Frequently Asked Questions

### Q1: What is the difference between an Application Load Balancer (ALB) and a Network Load Balancer (NLB)?
**Answer**: ALB operates at **Layer 7 (Application)** and routes traffic based on HTTP/HTTPS attributes (URLs, HTTP headers, cookies). It performs TLS termination and HTTP packet inspection. NLB operates at **Layer 4 (Transport)**, handling raw TCP/UDP streams at the network layer with extreme low latency and millions of requests per second capability.

### Q2: What is the difference between Stateful and Stateless Firewalls?
**Answer**: A **Stateful** firewall (e.g. AWS Security Group) automatically tracks connection states. If inbound traffic is allowed on port 443, outbound return traffic is automatically allowed regardless of outbound rules. A **Stateless** firewall (e.g. AWS NACL) evaluates every packet independently in both directions, requiring explicit inbound and outbound rules for both request and response traffic.

---

## Interview Questions

### Beginner Questions

#### Q1: What is the difference between TCP and UDP?
- **Difficulty**: Beginner
- **Expected Answer**: TCP is connection-oriented, reliable, guarantees packet ordering, and uses a 3-way handshake. UDP is connectionless, unreliable, offers no ordering guarantees, but delivers extremely low latency.
- **Detailed Explanation**:
  TCP uses sequence numbers, acknowledgements (`ACK`), flow control (sliding window), and retransmission of lost packets. Used for web (HTTP), email (SMTP), file transfers (FTP), and SSH.
  UDP sends raw datagrams without establishing a connection. Used for streaming video, VoIP, online gaming, and DNS lookups where speed outweighs lost packet recovery.
- **Why Interviewer Asked This**: Core networking protocol fundamental question.
- **Common Wrong Answer**: *"UDP is an older version of TCP."*
- **Best Answer**: Compare TCP reliability and handshakes vs UDP speed and header lightness.
- **Production Example**: HTTP/1.1 uses TCP; HTTP/3 (QUIC) uses UDP for faster connection establishment.
- **Follow-up Questions**:
  - What are the header sizes of TCP vs UDP?

---

#### Q2: What happens when you enter `https://api.example.com` in your browser?
- **Difficulty**: Beginner
- **Expected Answer**: DNS resolution -> TCP 3-Way Handshake -> TLS Handshake -> HTTP GET Request -> Server Processing -> HTTP Response -> Rendering.
- **Detailed Explanation**:
  1. Browser checks cache, `/etc/hosts`, and queries DNS resolver to resolve `api.example.com` to IP `192.0.2.1`.
  2. Browser initiates TCP 3-Way Handshake (SYN -> SYN-ACK -> ACK) to port 443.
  3. Browser and server perform TLS Handshake to negotiate encryption keys and validate SSL certificates.
  4. Browser sends HTTP GET request: `GET / HTTP/1.1`.
  5. Server/Load Balancer processes request and returns HTTP `200 OK` with JSON/HTML payload.
  6. TCP connection is kept alive or closed via 4-Way Teardown.
- **Why Interviewer Asked This**: Universal networking interview question evaluating complete stack understanding.
- **Common Wrong Answer**: Vague summary skipping TLS or TCP handshakes.
- **Best Answer**: Walk through all 6 stages systematically.
- **Production Example**: Troubleshooting latencies across DNS, TLS, and TTFB phases using `curl -w`.
- **Follow-up Questions**:
  - How does TLS 1.3 shorten the handshake latency compared to TLS 1.2?

---

### Intermediate Questions

#### Q3: What is CIDR `/24` and how many usable hosts does it support in an AWS VPC?
- **Difficulty**: Intermediate
- **Expected Answer**: A `/24` CIDR prefix leaves 8 bits for host addressing ($2^8 = 256$ total IPs). In an AWS VPC, AWS reserves 5 IP addresses, leaving **251 usable host IPs**.
- **Detailed Explanation**:
  Subnet mask for `/24` is `255.255.255.0`.
  Total IPs = $2^{(32 - 24)} = 256$.
  AWS Reserved IPs:
  - `.0`: Network Address
  - `.1`: VPC Router
  - `.2`: DNS Server (AmazonProvidedDNS)
  - `.3`: Future AWS expansion
  - `.255`: Network Broadcast Address
- **Why Interviewer Asked This**: Tests practical cloud networking math competence.
- **Common Wrong Answer**: *"254 usable IPs."* (Correct for standard Linux networks, incorrect for AWS VPCs).
- **Best Answer**: State 256 total IPs, explicitly highlighting the 5 AWS reserved addresses.
- **Production Example**: Sizing Kubernetes EKS node subnets to prevent IP exhaustion during pod scaling.
- **Follow-up Questions**:
  - How many usable IPs exist in a `/28` subnet in AWS?

---

### Advanced Questions

#### Q4: Explain the difference between SNAT (Source NAT) and DNAT (Destination NAT) in Linux `iptables`.
- **Difficulty**: Advanced
- **Expected Answer**: SNAT modifies the source IP of packets heading outbound (used by NAT Gateways to grant private subnet instances Internet access). DNAT modifies the destination IP of incoming packets (used to forward external public port traffic to internal private server IPs).
- **Detailed Explanation**:
  - **SNAT (Source NAT)**: Executed in the `POSTROUTING` chain of iptables `nat` table. Replaces private IP (`10.0.1.45`) with public gateway IP (`203.0.113.5`) before packet leaves external interface.
  - **MASQUERADE**: Special form of SNAT for dynamic IP external interfaces.
  - **DNAT (Destination NAT)**: Executed in the `PREROUTING` chain of iptables `nat` table. Replaces public destination IP (`203.0.113.5:80`) with internal server IP (`10.0.1.45:8080`).
- **Why Interviewer Asked This**: Evaluates deep Linux kernel packet routing and firewall mastery.
- **Common Wrong Answer**: Mixing up source and destination modification points in the network stack.
- **Best Answer**: Detail `POSTROUTING` vs `PREROUTING` chain execution and explain NAT Gateway vs Reverse Proxy use cases.
- **Production Example**: Writing `iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE` on a Linux router node.
- **Follow-up Questions**:
  - Why is DNAT performed in `PREROUTING` while SNAT is performed in `POSTROUTING`?

---

### Scenario-Based Questions

#### Q5: Scenario: Users report intermittent packet loss and high latency to an application hosted in AWS. How do you triage whether the issue is caused by AWS infrastructure, client ISP, or application CPU saturation?
- **Difficulty**: Scenario-Based
- **Expected Answer**: Systematic diagnostic isolation using `mtr`, ping sweep, VPC Flow Logs, and EC2 CloudWatch metrics.
- **Detailed Explanation**:
  1. **Run `mtr --report api.example.com`**: Analyzes packet loss and latency at every intermediate router hop between client and destination. If packet loss begins at hop 3 (ISP router), the issue is external to AWS.
  2. **Inspect AWS CloudWatch EC2 / ALB Metrics**: Check CPU utilization and `CPUCreditBalance`. If CPU is at 100%, the instance is throttling TCP packet processing.
  3. **Inspect VPC Flow Logs**: Search for dropped packets (`REJECT` action) caused by Security Group or NACL limits.
  4. **Check Network Interface Drops**: Inspect `ethtool -S eth0` on EC2 instance for `rx_dropped` or `tx_dropped` counters.
- **Why Interviewer Asked This**: Evaluates real-world production network troubleshooting capability.
- **Common Wrong Answer**: Blaming AWS support immediately without running network diagnostics.
- **Best Answer**: Present a systematic triage path: Client MTR -> VPC Flow Logs -> OS Socket Metrics -> Host CPU Saturation.
- **Production Example**: Isolating intermediate transit provider packet loss using `mtr`.
- **Follow-up Questions**:
  - What is Path MTU Discovery and how can ICMP blocking cause silent packet drops?

---

## HR Perspective

### How Interview Panels Evaluate DevOps Candidates on Networking

```text
+-----------------------------------------------------------------------+
|                 NETWORKING EVALUATION SCORECARD                       |
+-----------------------------------------------------------------------+
| 1. Conceptual Protocol Mechanics (35%)                                |
|    - TCP vs UDP, OSI/TCP-IP layers, DNS resolution hierarchy         |
+-----------------------------------------------------------------------+
| 2. Cloud & System Practical Application (40%)                         |
|    - AWS VPC architecture, CIDR subnetting, Security Groups vs NACLs  |
+-----------------------------------------------------------------------+
| 3. Diagnostics & Troubleshooting (25%)                                |
|    - Methodical use of tcpdump, dig, curl -w, ss, mtr, iptables       |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

### Essential Networking Diagnostic Command Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Networking Task     | Primary Command / Tool                                          |
+---------------------+-----------------------------------------------------------------+
| Test IP Reachability| ping -c 4 <IP> \| mtr <domain>                                  |
| Trace Network Hops  | traceroute <domain> \| tracepath <domain>                       |
| Inspect Listening Sockets | ss -tulpn \| lsof -i :<port>                              |
| Deep DNS Lookup     | dig +trace <domain> \| dig TXT <domain> +short                  |
| Test TCP Port Socket| nc -zv <IP> <port>                                              |
| Capture Raw Packets | sudo tcpdump -i eth0 -n port 443 -w dump.pcap                   |
| Measure HTTP Latency| curl -w "Connect: %{time_connect}s TTFB: %{time_starttransfer}s"|
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Topic | Key Protocol / Primitive | Crucial Diagnostic Tool | Common Production Trap |
| :--- | :--- | :--- | :--- |
| **L4 Transport** | TCP 3-Way Handshake | `ss -tulpn` | Exhausting ephemeral ports (`TIME_WAIT` socket leak) |
| **DNS** | `A`, `CNAME`, `TXT` Records | `dig +trace` | TTL set too high during live cloud IP migrations |
| **HTTP/HTTPS** | TLS 1.3 Handshake | `curl -Iv` | Expired SSL certificates breaking microservice APIs |
| **Firewalls** | AWS Security Groups (Stateful) | `iptables -L -n -v` | Forgetting return traffic rules in stateless NACLs |
| **Load Balancing**| Layer 7 (ALB) vs Layer 4 (NLB) | `curl -w` | Missing HTTP health check endpoints returning 502/503 |

---

## Summary

This masterclass has provided complete coverage of enterprise networking, the OSI and TCP/IP protocol stacks, IP subnetting, DNS resolution architecture, HTTP/HTTPS and TLS encryption, load balancing, firewalls, Linux CLI network diagnostics, AWS VPC cloud networking, and production incident troubleshooting.

Proceed next to `04-Git.md` to master version control, Git internals, branching strategies, and collaborative delivery workflows.

---

## Additional Resources

- **IETF RFC 793 (TCP Specification)**: [datatracker.ietf.org/doc/html/rfc793](https://datatracker.ietf.org/doc/html/rfc793)
- **AWS VPC User Guide**: [docs.aws.amazon.com/vpc](https://docs.aws.amazon.com/vpc/)
- **Wireshark User Guide**: [wireshark.org/docs](https://www.wireshark.org/docs/)

---

*(End of 03-Networking.md)*
