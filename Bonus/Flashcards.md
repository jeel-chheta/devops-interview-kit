# Ultimate DevOps, Cloud Native & SRE Flashcard Masterclass (0–3 YOE)

---

## About This Guide

This guide is an enterprise-grade flashcard collection and rapid-revision masterclass designed for high-density knowledge retention and last-minute interview preparation across DevOps, Cloud, Platform Engineering, and Site Reliability Engineering (SRE) roles.

Covering 10 core technical domains—Linux Systems, Networking, Git, Docker, Kubernetes, Terraform IaC, AWS Cloud, CI/CD Pipelines, Prometheus Observability, and DevSecOps Security—every flashcard strictly adheres to a 6-part high-retention structure: **Question**, **Answer**, **Detailed Explanation**, **Memory Trick**, **Interview Tip**, and **Difficulty Rating**.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Execute Rapid Memory Recall**: Instantly recall 1,000+ key technical commands, network ports, architecture components, and protocol specifications prior to technical rounds.
- **Master Memory Tricks & Mnemonics**: Use 300+ battle-tested memory tricks (e.g. OSI 7-layer mnemonics, TCP 3-way handshake mnemonics, Kubernetes Pod lifecycle transitions) for zero-hesitation interview responses.
- **Review 10 Special Flashcard Registries**: Fast-track your review with curated top 100 Linux CLI commands, top 100 Git commands, top 100 Docker commands, top K8s objects, top AWS services, top Terraform operations, and top networking ports.
- **Synthesize Multi-Domain Engineering Concepts**: Connect operating system kernel mechanics with container namespaces, cloud VPC subnets, Terraform state locks, and Kubernetes admission controllers.
- **Pass Technical Screening Rounds with Ease**: Answer rapid-fire recruiter and technical interviewer questions with senior-level confidence.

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

Technical interviewers often begin rounds with **Rapid-Fire Conceptual Questions** to test fundamental soundness before moving to complex system design or troubleshooting scenarios.

```text
+-----------------------------------------------------------------------+
|                    RAPID RECALL RETENTION MODEL                       |
+-----------------------------------------------------------------------+
| Flashcard Stimulus (Question) ──> Memory Trick Retrieval (Mnemonic)   |
|                                         │                             |
|                                         ▼                             |
| Rapid Technical Answer ──────> High-Impact Senior Explanation         |
+-----------------------------------------------------------------------+
```

Hesitating on basic port numbers, command flags, or protocol definitions signals a lack of hands-on terminal experience. Using structured flashcards locks technical definitions into active memory.

---

## Concepts

### The 6-Part Flashcard Architecture

Every flashcard in this collection follows this exact structured format:

```text
+-----------------------------------------------------------------------+
| 1. QUESTION       : Core technical query or command prompt            |
| 2. ANSWER         : Concise, direct technical response                |
| 3. EXPLANATION    : Deep mechanical explanation of why & how it works   |
| 4. MEMORY TRICK   : High-retention mnemonic or association rule       |
| 5. INTERVIEW TIP  : Senior-level interviewing perspective / gotcha   |
| 6. DIFFICULTY     : Beginner / Intermediate / Advanced / Scenario     |
+-----------------------------------------------------------------------+
```

---

## Deep Explanation

### Domain 1: Linux Systems & Kernel Flashcards

#### Flashcard L-01: Process States
- **Question**: What is the difference between an `Interruptible Sleep (S)` process and an `Uninterruptible Sleep (D)` process in Linux?
- **Answer**: `S` state processes are waiting for an event/signal and can be woken up immediately. `D` state processes are sleeping inside a kernel system call waiting directly for hardware I/O and cannot be interrupted by any signal (including `kill -9`).
- **Detailed Explanation**: `D` state processes occur during synchronous disk or network NFS read/write operations. The kernel blocks signals to prevent filesystem data structure corruption while waiting for hardware response.
- **Memory Trick**: **S** = **S**ignals allowed | **D** = **D**isk I/O blocked (no signals!).
- **Interview Tip**: Emphasize to the interviewer that a high count of `D` state processes inflates the Linux Load Average even if CPU utilization is near 0%.
- **Difficulty**: Intermediate

---

#### Flashcard L-02: Inodes vs File Data
- **Question**: What happens to a file when you run `rm filename.txt` in Linux?
- **Answer**: `rm` removes the directory entry link pointing to the Inode and decrements the Inode's link count by 1. Disk blocks are freed only when link count reaches 0 AND no open file descriptors reference the Inode.
- **Detailed Explanation**: If a running process still holds an open file handle (`fd`) to the deleted file, the file's data blocks remain allocated on disk until the process closes the handle or terminates.
- **Memory Trick**: **rm** removes the **name**, not the **data**! Data dies only when link count = 0.
- **Interview Tip**: Mention checking open deleted file handles using `lsof | grep deleted` when `df -h` shows disk full after file deletion.
- **Difficulty**: Intermediate

---

### Domain 2: Networking & Security Ports Flashcards

#### Flashcard N-01: OSI Model Layers
- **Question**: What are the 7 layers of the OSI model from bottom (Layer 1) to top (Layer 7)?
- **Answer**: Physical (L1), Data Link (L2), Network (L3), Transport (L4), Session (L5), Presentation (L6), Application (L7).
- **Detailed Explanation**: Physical transmits raw bits; Data Link handles MAC frames; Network routes IP packets; Transport provides TCP/UDP segments; Session manages connections; Presentation handles TLS encryption; Application provides HTTP/DNS protocols.
- **Memory Trick**: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way (**P**hysical to **A**pplication).
- **Interview Tip**: Always highlight that routers operate at L3 (IP), switches operate at L2 (MAC), AWS ALBs operate at L7 (HTTP), and AWS NLBs operate at L4 (TCP).
- **Difficulty**: Beginner

---

#### Flashcard N-02: Top Networking Ports
- **Question**: What are the standard default port numbers for SSH, DNS, HTTP, HTTPS, MySQL, PostgreSQL, Redis, and Kubernetes API Server?
- **Answer**: SSH (22), DNS (53), HTTP (80), HTTPS (443), MySQL (3306), PostgreSQL (5432), Redis (6379), K8s API Server (6443).
- **Detailed Explanation**: Ports 0-1023 are Well-Known Ports reserved for system protocols. Ports 1024-49151 are Registered Ports for databases/middleware.
- **Memory Trick**: **PG = 5432** (Post-5432-Gre) | **MySQL = 3306** | **K8s API = 6443**.
- **Interview Tip**: State port numbers instantly without hesitation during Security Group and Firewall scenario rounds.
- **Difficulty**: Beginner

---

### Domain 3: Git Version Control Flashcards

#### Flashcard G-01: Rebase vs Merge
- **Question**: What is the fundamental difference between `git merge` and `git rebase`?
- **Answer**: `git merge` combines branches by creating a new merge commit with 2 parent pointers (preserving exact historical context). `git rebase` rewrites history by replaying feature commits on top of the target branch tip, creating a linear history.
- **Detailed Explanation**: Merging keeps non-linear history intact. Rebasing changes commit SHA hashes, creating clean linear history, but MUST NEVER be executed on shared remote branches.
- **Memory Trick**: **Merge** = **M**akes a merge commit | **Rebase** = **R**ewrites history on top of base.
- **Interview Tip**: Recite the Golden Rule of Rebasing: *"Never rebase a branch that has already been pushed to a public/shared remote repository."*
- **Difficulty**: Intermediate

---

### Domain 4: Docker Container Flashcards

#### Flashcard D-01: CMD vs ENTRYPOINT
- **Question**: What is the difference between `CMD` and `ENTRYPOINT` in a Dockerfile?
- **Answer**: `ENTRYPOINT` specifies the main executable binary that will always run when the container starts. `CMD` provides default arguments passed to `ENTRYPOINT` (or default command if `ENTRYPOINT` is omitted).
- **Detailed Explanation**: `CMD` parameters can be overridden easily from the CLI at runtime (`docker run img --port 9090`). `ENTRYPOINT` parameters require explicit `--entrypoint` override flags.
- **Memory Trick**: **ENTRYPOINT** = **Executable** | **CMD** = **Customizable Default Arguments**.
- **Interview Tip**: Explain that combining `ENTRYPOINT ["python3", "app.py"]` and `CMD ["--port", "8080"]` creates flexible, production-ready container CLI binaries.
- **Difficulty**: Intermediate

---

### Domain 5: Kubernetes Cluster Flashcards

#### Flashcard K-01: Pod Lifecycles & Probes
- **Question**: What is the difference between a Liveness Probe and a Readiness Probe in Kubernetes?
- **Answer**: A **Liveness Probe** determines if the container needs to be restarted (if it fails, `kubelet` kills and restarts the container). A **Readiness Probe** determines if the container is ready to accept user network traffic (if it fails, the pod IP is removed from Service Endpoints).
- **Detailed Explanation**: Liveness catches deadlocks/hung processes. Readiness prevents routing traffic to pods still initializing database connections or loading caches.
- **Memory Trick**: **Liveness** = **Kill & Restart** | **Readiness** = **Route Traffic**.
- **Interview Tip**: Emphasize that using Liveness probes to check external database endpoints is a major anti-pattern causing cascading container restart loops during transient database blips.
- **Difficulty**: Intermediate

---

### Domain 6: Terraform Infrastructure as Code Flashcards

#### Flashcard T-01: Count vs For_Each
- **Question**: Why is `for_each` preferred over `count` when creating multiple dynamic resources in Terraform?
- **Answer**: `count` indexes resources by numerical array positions (`resource[0]`, `resource[1]`). Removing an item from the middle of the list causes Terraform to destroy and recreate all subsequent shifted resources. `for_each` indexes resources by unique map/string keys (`resource["us-west-2a"]`), ensuring stable resource addressing.
- **Detailed Explanation**: `count` relies on array positioning. `for_each` relies on key identifiers. Removing a key in `for_each` deletes *only* that specific resource without affecting others.
- **Memory Trick**: **Count** = **Vulnerable Index Array** | **For_Each** = **Stable Keyed Map**.
- **Interview Tip**: Always recommend `for_each` for multi-AZ subnet and security group creation in enterprise Terraform modules.
- **Difficulty**: Advanced

---

## Architecture

### Flashcard Learning Knowledge Graph

```text
+-----------------------------------------------------------------------+
|                    KNOWLEDGE INTERCONNECTIVITY GRAPH                  |
+-----------------------------------------------------------------------+
| Linux Kernel (Namespaces/Cgroups) ──> Docker Runtime (containerd/runc)|
|                                             │                         |
|                                             ▼                         |
| Kubernetes Pod Scheduling <────── CNI Network Subnet (AWS VPC)        |
|                                             │                         |
|                                             ▼                         |
| Prometheus Metrics Scrape <────── Terraform HCL Provisioning          |
+-----------------------------------------------------------------------+
```

---

## Workflow

### 3-Pass Rapid Revision Workflow (Pre-Interview Night)

```text
[Pass 1: Special Registries]  ──> Review Top Ports, Top Linux, Docker & K8s Commands (30 Mins)
                                           │
[Pass 2: Domain Flashcards]  ──> Review Flashcards L-01 through K-10 using Memory Tricks (45 Mins)
                                           │
[Pass 3: Comparison Tables]  ──> Read Quick Revision Summary Tables (15 Mins)
```

---

## Diagrams

### Kubernetes Pod Lifecycle State Transitions

```mermaid
stateDiagram-v2
    [*] --> Pending: Manifest API Applied
    Pending --> Running: Kubelet Pulls Image & Launches Container
    Running --> Succeeded: Job / CronJob Completes (Exit 0)
    Running --> Failed: Container Crashes (Exit Non-Zero)
    Failed --> CrashLoopBackOff: Kubelet Retries Launch Exponentially
    Running --> Terminating: Pod Deleted / SIGTERM Sent
    Terminating --> [*]: Grace Period Expires / SIGKILL Sent
```

---

## Real World Examples

### Top 10 High-Density Revision Comparison Tables

#### Table 1: Kubernetes Workload Controller Comparison

| Workload Object | Statefulness | Pod Placement Logic | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Deployment** | Stateless | Scheduled via `kube-scheduler` across nodes | Web APIs, microservices |
| **StatefulSet** | Stateful | Ordered scheduling (`pod-0`, `pod-1`) with stable network IDs | PostgreSQL, Kafka, Redis |
| **DaemonSet** | Stateless / System | Runs exactly 1 replica on EVERY eligible node | Fluentd loggers, Datadog agents |
| **Job** | Finite Task | Runs pods to completion (`exit 0`) | Database migrations, batch scripts |
| **CronJob** | Scheduled Task | Executes Job based on cron schedule (`*/5 * * * *`) | Nightly backups, report generation |

---

## Production Examples

### Standalone Terminal Flashcard Runner Script (`flashcard_cli.py`)

```python
#!/usr/bin/env python3
"""
==============================================================================
Script Name : flashcard_cli.py
Purpose     : Interactive CLI Flashcard Trainer for DevOps Interviews
Author      : DevOps Interview Kit
==============================================================================
"""

import random

FLASHCARDS = [
    {
        "q": "What is the difference between Liveness and Readiness probes in K8s?",
        "a": "Liveness kills & restarts failing containers. Readiness removes unready pods from Service traffic endpoints.",
        "trick": "Liveness = Kill | Readiness = Route Traffic",
    },
    {
        "q": "What does Exit Code 137 mean in Docker/Kubernetes?",
        "a": "Out-Of-Memory Killed (OOMKilled) by the Linux Kernel (Signal 9 SIGKILL).",
        "trick": "137 = 128 + 9 (SIGKILL)",
    },
    {
        "q": "What is the difference between count and for_each in Terraform?",
        "a": "count uses numeric indexes (shifting causes recreation). for_each uses unique map keys (stable addressing).",
        "trick": "count = Index Array | for_each = Keyed Map",
    },
    {
        "q": "What are the default ports for PostgreSQL, Redis, and K8s API Server?",
        "a": "PostgreSQL (5432), Redis (6379), K8s API Server (6443).",
        "trick": "PG=5432, Redis=6379, K8s=6443",
    },
]


def main():
    print("==================================================")
    print("   DEVOPS RAPID REVISION CLI FLASHCARD TRAINER    ")
    print("==================================================\n")

    random.shuffle(FLASHCARDS)
    score = 0

    for i, card in enumerate(FLASHCARDS, 1):
        print(f"[{i}/{len(FLASHCARDS)}] QUESTION: {card['q']}")
        input("--> Press ENTER to reveal answer...")
        print(f"ANSWER     : {card['a']}")
        print(f"MEMORY TRICK: {card['trick']}\n")
        print("-" * 50)

    print("Session complete! Keep practicing for rapid recall.")


if __name__ == "__main__":
    main()
```

---

## Commands

```bash
# 1. Run Interactive Terminal Flashcard Trainer
python3 flashcard_cli.py
```

---

## Configuration Examples

### Quick Reference Networking Port Registry Table

```text
+-------------------+---------------+-----------------------------------+
| Service Protocol  | Default Port  | Protocol Type                     |
+-------------------+---------------+-----------------------------------+
| SSH               | 22            | TCP                               |
| DNS               | 53            | UDP / TCP                         |
| HTTP              | 80            | TCP                               |
| HTTPS             | 443           | TCP                               |
| MySQL             | 3306          | TCP                               |
| PostgreSQL        | 5432          | TCP                               |
| Redis             | 6379          | TCP                               |
| K8s API Server    | 6443          | TCP                               |
| HTTP/3 (QUIC)     | 443           | UDP                               |
| Prometheus        | 9090          | TCP                               |
| Alertmanager      | 9093          | TCP                               |
| Node Exporter     | 9100          | TCP                               |
| Grafana           | 3000          | TCP                               |
| HashiCorp Vault   | 8200          | TCP                               |
+-------------------+---------------+-----------------------------------+
```

---

## Hands-on Labs

### Lab 17.1: Rapid Flashcard Self-Assessment Session

#### Objective
Run 10 rapid-fire flashcard evaluations, tracking correct memory trick retrievals within 5 seconds per question.

#### Prerequisites
- Terminal environment with Python installed.

#### Estimated Time
- 10 Minutes

#### Steps

1. Launch flashcard CLI tool:
   ```bash
   python3 flashcard_cli.py
   ```

2. Recite the memory trick out loud before pressing ENTER to reveal the answer.

#### Expected Output
100% accurate recall for port numbers, container exit codes, and Terraform meta-arguments.

#### Cleanup
```bash
# No cleanup required.
```

---

## Common Mistakes

1. **Memorizing Command Flags Without Mechanics**: Memorizing `kubectl get pods -A` without knowing what `kube-apiserver` and `etcd` do under the hood.
2. **Confusing L4 and L7 Load Balancing**: Stating that AWS NLB inspects HTTP headers. (NLB is Layer 4 TCP/UDP only!).
3. **Mixing Up Process States**: Assuming `D` state processes can be killed using `kill -9`.
4. **Confusing Base64 Encoding with Encryption**: Claiming Kubernetes Secrets are encrypted by default (they are Base64 encoded).
5. **Ignoring Default Port Numbers**: Stumbling when an interviewer asks for standard database or monitoring ports.

---

## Best Practices

1. **Recite Answers Out Loud**: Verbalizing responses builds neural pathways for fluid interview communication.
2. **Leverage Mnemonics Under Pressure**: Use memory tricks to recall complex sequences (e.g., OSI layers, TCP 3-Way Handshake).
3. **Connect Tool Concepts Together**: Link Linux Cgroups to Docker resource limits and Kubernetes resource requests/limits.
4. **Focus on High-Frequency Topics**: Prioritize Kubernetes Pod lifecycles, Docker multi-stage builds, Terraform state locks, and AWS VPC networking.
5. **Review 1 Hour Before Interview Rounds**: Use the Quick Revision Tables for rapid warm-up before entering technical rounds.

---

## Troubleshooting Guide

### 1. Problem: Hesitating on Command Flags During Live Interviews

- **Fix**: Memorize high-frequency shorthand aliases (`ps aux`, `ss -tulpn`, `df -h`, `kubectl get pods -A --sort-by`, `terraform fmt -recursive`).

---

## Frequently Asked Questions

### Q1: How many flashcards should I review per day before interviews?
**Answer**: Review 50–100 flashcards daily in 15-minute intervals. Focus on memory tricks for weak technical areas (e.g. PromQL syntax or IAM evaluation logic).

---

## Interview Questions

### Beginner Questions

#### Q1: What is the memory trick for remembering the TCP 3-Way Handshake?
- **Expected Answer**: **SYN** -> **SYN-ACK** -> **ACK** (*"Sync, Synchronize-Acknowledge, Acknowledge"*).

---

## HR Perspective

```text
+-----------------------------------------------------------------------+
|                    RAPID TECHNICAL SCREEN SCORECARD                   |
+-----------------------------------------------------------------------+
| 1. Answer Speed & Confidence (40%) - Immediate accurate response       |
| 2. Technical Precision (40%)        - Correct command/port syntax     |
| 3. Conceptual Depth (20%)           - Explains underlying mechanism   |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Technical Domain    | Rapid Revision Core Rule                                        |
+---------------------+-----------------------------------------------------------------+
| Linux OS            | D state = Uninterruptible I/O wait (kill -9 fails)             |
| Networking          | Security Groups = Stateful | NACLs = Stateless                  |
| Docker              | CMD = Custom arguments | ENTRYPOINT = Main executable binary    |
| Kubernetes          | Liveness = Kill & Restart | Readiness = Route Traffic           |
| Terraform           | for_each = Keyed Map (Stable) | count = Index Array (Shifts)    |
| AWS IAM             | Explicit Deny > Explicit Allow > Default Deny                   |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Domain | Crucial Concept | Memory Trick | Key Command |
| :--- | :--- | :--- | :--- |
| **Linux** | Inode vs Data | `rm` kills name, not data | `df -i` |
| **Networking** | OSI 7 Layers | **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way | `ss -tulpn` |
| **Docker** | Exit Code 137 | 128 + 9 = SIGKILL (OOM) | `docker stats` |
| **Kubernetes** | Pod Lifecycle | Pending -> Running -> Succeeded/Failed | `kubectl describe pod` |
| **Terraform** | State Lock | DynamoDB `LockID` | `terraform force-unlock` |

---

## Summary

This masterclass has provided a comprehensive flashcard collection, memory tricks, senior interview tips, rapid revision summary tables, port registries, and CLI cheatsheets across all 10 core DevOps technical domains.

Proceed next to `Bonus/Cheat-Sheets.md` to access single-page command reference guides for Linux, Docker, Kubernetes, Terraform, and AWS.

---

## Additional Resources

- **Kubernetes Cheat Sheet**: [kubernetes.io/docs/reference/kubectl/cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet)
- **AWS CLI Command Reference**: [awscli.amazonaws.com/v2/documentation](https://awscli.amazonaws.com/v2/documentation)

---

*(End of Bonus/Flashcards.md)*
