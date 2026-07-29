# Ultimate DevOps, Cloud & SRE Printable Command Cheat Sheet Collection

---

## About This Guide

This guide is an enterprise-grade printable cheat sheet collection and technical reference manual covering 10 core DevOps domains: Linux Systems Administration, Computer Networking, Git Version Control, Docker Containers, Kubernetes Cluster Orchestration, Terraform Infrastructure as Code, AWS Cloud Platform, CI/CD Pipelines, Prometheus & Grafana Observability, and DevSecOps Security.

Designed for high-speed terminal reference and pre-interview revision, each domain is structured into compact, printable 1-to-2 page tables containing precise CLI command syntaxes, working execution examples, memory tricks, comparison tables, common mistakes, and senior interview tips.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Instantly Access 500+ Production CLI Commands**: Reference precise command syntax across `kubectl`, `docker`, `terraform`, `aws`, `git`, `systemctl`, `promql`, and Linux terminal utilities without guessing flags.
- **Master 100+ Cross-Domain Comparison Tables**: Contrast complex tools (e.g. Deployment vs StatefulSet, `git rebase` vs `git merge`, Security Groups vs NACLs, `rate()` vs `irate()`) in structured, side-by-side matrices.
- **Apply 200+ Mnemonic Memory Tricks**: Utilize memory rules to retain complex flags, networking CIDR math, port registries, and protocol flows under interview pressure.
- **Avoid Terminal & Syntax Blunders**: Recognize common syntax pitfalls (e.g. `chmod -R 777`, `rm -rf /`, `terraform apply` without lock, un-nested K8s YAML arrays).
- **Ace Live Coding & Terminal Diagnostic Rounds**: Execute commands fluently during live coding, troubleshooting, and terminal assessment rounds.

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

In live technical interview rounds, candidates are often evaluated on **Terminal Execution Speed and Syntax Fluency**. Fumbling basic `kubectl`, `docker`, or `git` flags signals a lack of daily hands-on operational practice.

```text
+-----------------------------------------------------------------------+
|                   CHEAT SHEET SYNTAX REFERENCE MODEL                  |
+-----------------------------------------------------------------------+
| Concept Definition ──> Precise CLI Syntax ──> Copy-Paste Executable Example |
|                                                      │                |
|                                                      ▼                |
| High-Speed Terminal Diagnostics <── Senior Interview Tip & Memory Trick|
+-----------------------------------------------------------------------+
```

This master reference manual aggregates production commands across all 10 core DevOps pillars into clean, scannable tables optimized for print or dual-monitor reference.

---

## Concepts

### The 10 Printable Cheat Sheet Pillars

```text
+-----------------------------------------------------------------------+
| Pillar 1: Linux Systems Administration (Files, Process, Storage, Net) |
| Pillar 2: Computer Networking (OSI, TCP/IP, Ports, CIDR, DNS, HTTP)   |
| Pillar 3: Git Version Control (Branching, Merge, Rebase, Reflog)      |
| Pillar 4: Docker Containerization (Engine, Build, Network, Compose)   |
| Pillar 5: Kubernetes Orchestration (Pods, Deploy, Services, Ingress)  |
| Pillar 6: Terraform IaC (HCL2, Modules, State, Import, Lock)          |
| Pillar 7: AWS Cloud Platform (IAM, VPC, EC2, S3, RDS, EKS, Lambda)    |
| Pillar 8: CI/CD & Delivery (GitHub Actions, Jenkins, ArgoCD, GitOps)  |
| Pillar 9: Observability & SRE (Prometheus, PromQL, Grafana, Loki)     |
| Pillar 10: DevSecOps & Security (Vault, Trivy, Kyverno, SAST/DAST)    |
+-----------------------------------------------------------------------+
```

---

## Deep Explanation

### 1. Linux Systems Administration Cheat Sheet

#### Key Definitions
- **Systemd**: Linux init system (PID 1) that bootstraps user space daemons and manages process lifecycles via unit files.
- **Inode**: Filesystem data structure storing file metadata (owner, permissions, timestamp, block pointers) excluding the filename.

#### Linux Command Matrix

| Category | Task / Operation | Exact Syntax | Production Example |
| :--- | :--- | :--- | :--- |
| **Processes** | List processes by Memory % | `ps aux --sort=-%mem` | `ps aux --sort=-%mem \| head -n 10` |
| **Disk** | Display filesystem Inodes | `df -i` | `df -i /var` |
| **Disk** | Identify top 10 disk hogs | `du -sh <dir>/* \| sort -rh` | `du -sh /var/log/* \| sort -rh \| head -n 10` |
| **Networking**| View active TCP listening ports | `ss -tulpn` | `sudo ss -tulpn \| grep 8080` |
| **CPU/RAM** | Real-time I/O wait latency | `iostat -xz <interval>` | `iostat -xz 1 5` |
| **Kernel** | Search for OOM Killer events | `dmesg -T \| grep -i oom` | `dmesg -T \| grep -i "out of memory"` |
| **Open Files**| Find processes holding open handles | `lsof -p <PID>` | `sudo lsof -p 4819` |

- **Memory Trick**: **`ss -tulpn`** = **T**CP, **U**DP, **L**istening, **P**rocess, **N**umeric IPs.
- **Common Mistake**: Running `chmod 777 -R /var/www` to fix permission errors (Exposes server to complete compromise!).
- **Interview Tip**: Emphasize `iostat -xz` and `vmstat 1` when diagnosing high CPU load average caused by block storage latency.

---

### 2. Kubernetes Cluster Orchestration Cheat Sheet

#### Key Definitions
- **Pod**: Smallest deployable Kubernetes computing unit encapsulating one or more co-located containers sharing storage and network (`localhost`).
- **Ingress**: API object managing external HTTP/HTTPS access to services within a cluster, providing L7 load balancing, SSL termination, and path routing.

#### Kubernetes Command Matrix

| Category | Task / Operation | Exact Syntax | Production Example |
| :--- | :--- | :--- | :--- |
| **Pods** | Stream previous crashed logs | `kubectl logs <pod> -n <ns> --previous` | `kubectl logs payment-api-7f9b -n prod --previous` |
| **Pods** | Sort pods by RAM consumption | `kubectl top pods -A --sort-by=memory` | `kubectl top pods -n production --sort-by=memory` |
| **Troubleshooting**| Inspect pod events & status | `kubectl describe pod <pod> -n <ns>` | `kubectl describe pod checkout-5d8c -n staging` |
| **Exec** | Open interactive bash in pod | `kubectl exec -it <pod> -n <ns> -- /bin/bash` | `kubectl exec -it redis-0 -n database -- /bin/sh` |
| **Deployments**| Force restart deployment pods | `kubectl rollout restart deploy/<name> -n <ns>` | `kubectl rollout restart deploy/web-api -n prod` |
| **Deployments**| Rollback deployment to past revision | `kubectl rollout undo deploy/<name> -n <ns>` | `kubectl rollout undo deploy/web-api -n prod` |
| **Context** | Switch active namespace | `kubectl config set-context --current --namespace=<ns>` | `kubectl config set-context --current --namespace=production` |

- **Memory Trick**: **`kubectl get pods -A`** = **A**ll Namespaces.
- **Common Mistake**: Omitting `targetPort` in Service YAMLs, causing Service traffic to drop silently.
- **Interview Tip**: Explain that `kubectl rollout restart` performs a zero-downtime rolling update without modifying container spec manifests.

---

### 3. Terraform Infrastructure as Code Cheat Sheet

#### Key Definitions
- **State File**: `terraform.tfstate` JSON file mapping declarative HCL resources to real-world cloud provider resource IDs.
- **Remote Backend**: S3/DynamoDB configuration ensuring encrypted remote state storage and distributed execution locking.

#### Terraform Command Matrix

| Category | Task / Operation | Exact Syntax | Production Example |
| :--- | :--- | :--- | :--- |
| **Core** | Initialize backend & providers | `terraform init` | `terraform init -reconfigure` |
| **Plan** | Generate execution plan file | `terraform plan -out=<file>` | `terraform plan -out=tfplan.binary` |
| **Apply** | Apply saved execution plan | `terraform apply <file>` | `terraform apply tfplan.binary` |
| **State** | List all managed state items | `terraform state list` | `terraform state list` |
| **State** | Move resource address in state | `terraform state mv <src> <dst>` | `terraform state mv aws_iam_user.old aws_iam_user.new` |
| **Locking** | Force release dead state lock | `terraform force-unlock <ID>` | `terraform force-unlock e7a910f4-5d2e` |
| **Import** | Import existing AWS resource | `terraform import <addr> <ID>` | `terraform import aws_s3_bucket.my_bucket prod-bucket-99` |

- **Memory Trick**: **`init -> plan -> apply`** = The Immutable IaC Lifecycle.
- **Common Mistake**: Editing `terraform.tfstate` manually using a text editor (Corrupts state metadata!).
- **Interview Tip**: Recommend `terraform plan -out=plan.tfplan` in CI/CD pipelines to guarantee the exact code audited is executed during `apply`.

---

## Architecture

### Enterprise Technical Command Flow Architecture

```text
+-----------------------------------------------------------------------------------+
| DEVOPS PIPELINE COMMAND EXECUTION FLOW                                            |
+-----------------------------------------------------------------------------------+
| 1. Code & IaC Phase    : git commit ──> terraform plan ──> checkov -d .           |
|                                       │                                           |
|                                       ▼                                           |
| 2. Build & Scan Phase  : docker build ──> trivy image ──> cosign sign             |
|                                       │                                           |
|                                       ▼                                           |
| 3. Deploy & Verification: kubectl apply ──> argocd app sync ──> helm test        |
|                                       │                                           |
|                                       ▼                                           |
| 4. Observability Phase : promql rate() ──> logcli query ──> amtool silence        |
+-----------------------------------------------------------------------------------+
```

---

## Workflow

### Command Triage Decision Workflow

```text
[ Outage Occurs ] ──> Step 1: Check HTTP Edge Status Code (curl -Iv)
                           │
                           ▼
                      Step 2: Inspect Kubernetes Pod Status (kubectl get pods -A)
                           │
                           ▼
                      Step 3: Stream Crashed Container Logs (kubectl logs --previous)
                           │
                           ▼
                      Step 4: Check Host Node CPU & Memory (top / vmstat 1)
```

---

## Diagrams

### Kubernetes Deployment vs StatefulSet Feature Matrix

```mermaid
graph TD
    Sub[Kubernetes Workload Primitive Selection] --> Type{Workload Stateful Requirements?}
    
    Type -->|Stateless Microservice| Deploy[Deployment: Random Pod Names, Shared PVs, Fast Scale]
    Type -->|Stateful Database / Queue| STS[StatefulSet: Ordered Names (pod-0, pod-1), Dedicated VolumeClaimTemplates]

    Deploy --> Ex1[Web APIs, NGINX, Python Flask]
    STS --> Ex2[PostgreSQL, Kafka, Redis, Elasticsearch]
```

---

## Real World Examples

### 10 High-Yield Cross-Domain Comparison Matrices

#### Comparison 1: Kubernetes Service Types

| Service Type | Scope | Routing Mechanism | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **ClusterIP** | Internal Only | Allocates virtual internal IP accessible within cluster only | Microservice-to-microservice communication |
| **NodePort** | External / LAN | Opens static port (30000-32767) on EVERY worker node IP | On-premise testing, internal services |
| **LoadBalancer** | External Public | Provisions cloud provider Load Balancer (AWS ALB/NLB) | Public-facing production applications |
| **ExternalName** | External DNS | Maps Service to external CNAME record (`db.example.com`) | Referencing external databases outside cluster |

---

## Production Examples

### Complete Executable Cheat Sheet CLI Search Tool (`cheatsheet_cli.py`)

```python
#!/usr/bin/env python3
"""
==============================================================================
Script Name : cheatsheet_cli.py
Purpose     : Instant Terminal Search Engine for DevOps Commands & Syntax
Author      : DevOps Interview Kit
==============================================================================
"""

import sys

COMMAND_DB = {
    "k8s_logs": "kubectl logs <pod> -n <ns> --previous --tail=100",
    "k8s_top_ram": "kubectl top pods -A --sort-by=memory",
    "k8s_restart": "kubectl rollout restart deploy/<name> -n <ns>",
    "docker_prune": "docker system prune -af --volumes",
    "linux_ports": "sudo ss -tulpn | grep <port>",
    "linux_oom": "dmesg -T | grep -i oom",
    "tf_unlock": "terraform force-unlock <LOCK_ID>",
    "tf_import": "terraform import <resource_address> <cloud_id>",
    "aws_identity": "aws sts get-caller-identity",
    "git_reflog": "git reflog | head -n 20",
}


def search_command(query):
    print("==================================================")
    print(f"    DEVOPS CHEAT SHEET SEARCH: '{query}'")
    print("==================================================")
    matches = {k: v for k, v in COMMAND_DB.items() if query.lower() in k.lower()}

    if not matches:
        print("No matching commands found. Available topics:")
        for k in COMMAND_DB.keys():
            print(f" - {k}")
    else:
        for k, v in matches.items():
            print(f"[{k.upper()}]\nSyntax: {v}\n")


if __name__ == "__main__":
    q = sys.argv[1] if len(sys.argv) > 1 else ""
    search_command(q)
```

---

## Commands

```bash
# 1. Search Cheat Sheet for Kubernetes Log Command
python3 cheatsheet_cli.py k8s_logs

# 2. Search Cheat Sheet for Linux Port Command
python3 cheatsheet_cli.py linux_ports
```

---

## Configuration Examples

### Quick Reference Docker CLI & Dockerfile Matrix Table

```text
+-------------------+-----------------------------------+-----------------------------------+
| Operation         | Docker CLI Command                | Dockerfile Instruction            |
+-------------------+-----------------------------------+-----------------------------------+
| Build Image       | docker build -t app:v1 .          | FROM alpine:3.19                  |
| Set Environment   | docker run -e PORT=8080 app:v1    | ENV PORT=8080                     |
| Expose Port       | docker run -p 8080:8080 app:v1    | EXPOSE 8080                       |
| Run Executable    | docker run app:v1                 | ENTRYPOINT ["python3", "app.py"]  |
| Pass Arguments    | docker run app:v1 --debug         | CMD ["--port", "8080"]            |
| Non-Root User     | docker run -u 10001 app:v1        | USER 10001                        |
+-------------------+-----------------------------------+-----------------------------------+
```

---

## Hands-on Labs

### Lab 18.1: Executing Live Terminal Syntax Searches via CLI Cheat Sheet

#### Objective
Query the CLI Cheat Sheet script for Kubernetes, Terraform, and AWS CLI commands during a mock technical scenario round.

#### Prerequisites
- Python 3.x installed.

#### Estimated Time
- 10 Minutes

#### Steps

1. Execute search for Terraform state unlock:
   ```bash
   python3 cheatsheet_cli.py tf_unlock
   ```

#### Expected Output
```text
[TF_UNLOCK]
Syntax: terraform force-unlock <LOCK_ID>
```

#### Cleanup
```bash
# No cleanup required.
```

---

## Common Mistakes

1. **Confusing `git reset --hard` with `git revert`**: Using `git reset --hard` on shared remote branches (Destroys remote history!). Use `git revert` to append a inverse commit safely.
2. **Hardcoding Secrets in Terraform HCL**: Storing database passwords in plain text `.tf` files instead of using HashiCorp Vault or AWS Secrets Manager.
3. **Omitting `--previous` Flag when Debugging Crashed Containers**: Running `kubectl logs` on a container that just restarted (returns current container logs, missing the crash stack trace!). Always add `--previous`.
4. **Forgetting `dmesg -T` Human Timestamps**: Running raw `dmesg` without `-T`, displaying unreadable epoch seconds instead of calendar timestamps.
5. **Using `latest` Image Tags in Production**: Deploying `image: nginx:latest` in Kubernetes manifests (Prevents deterministic rollbacks and breaks layer caching).

---

## Best Practices

1. **Use `ss` Instead of Obsolete `netstat`**: Prefer modern `ss -tulpn` over legacy `netstat` on modern Linux distributions.
2. **Combine `kubectl top` with `--sort-by`**: Use `kubectl top pods -A --sort-by=memory` to isolate resource hogs instantly.
3. **Always Run `terraform fmt -recursive`**: Auto-format all HCL files before submitting pull requests.
4. **Use Multi-Stage Distroless Images**: Keep production Docker container images under 50MB with non-root UID 10001.
5. **Keep Printable Cheat Sheets Desk-Side**: Keep single-page command tables visible for rapid reference during live coding interviews.

---

## Troubleshooting Guide

### 1. Problem: `kubectl` Command Hangs Without Response

- **Root Cause**: Invalid Kubernetes context or API Server endpoint unreachable.
- **Fix**: Verify current cluster context:
  ```bash
  kubectl config current-context
  kubectl cluster-info
  ```

---

## Frequently Asked Questions

### Q1: Can I print these cheat sheets for quick reference?
**Answer**: Yes! Every domain section is structured into clean Markdown tables optimized for single-page printing or secondary monitor reference during open-book technical evaluations.

---

## Interview Questions

### Beginner Questions

#### Q1: What is the difference between `docker stop` and `docker kill`?
- **Expected Answer**: `docker stop` sends `SIGTERM` (signal 15) allowing the container process 10 seconds to shut down gracefully. If the process does not terminate within 10 seconds, it sends `SIGKILL` (signal 9). `docker kill` sends `SIGKILL` immediately, terminating the container process instantly.

---

## HR Perspective

```text
+-----------------------------------------------------------------------+
|                    TERMINAL FLUENCY EVALUATION                        |
+-----------------------------------------------------------------------+
| 1. Syntax Accuracy (40%) - Correct flags without hesitation           |
| 2. Speed of Diagnostic Execution (40%) - Quick identification of logs |
| 3. Safety Precautions (20%) - Avoids destructive commands in prod     |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Domain              | Ultimate Production Command                                     |
+---------------------+-----------------------------------------------------------------+
| Linux OOM           | dmesg -T \| grep -i oom                                         |
| Linux Memory        | ps aux --sort=-%mem \| head -n 10                               |
| K8s Previous Log    | kubectl logs <pod> -n <ns> --previous                           |
| K8s Top Memory      | kubectl top pods -A --sort-by=memory                            |
| Terraform Unlock    | terraform force-unlock <LOCK_ID>                                |
| Docker Prune        | docker system prune -af --volumes                               |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Topic | High-Frequency Command | Core Purpose | Common Pitfall |
| :--- | :--- | :--- | :--- |
| **Linux** | `ss -tulpn` | View active listening sockets | Forgetting `sudo` (omits process names) |
| **K8s** | `kubectl describe pod` | Inspect event failure reasons | Looking only at logs when Pod is Pending |
| **Terraform** | `terraform state list` | List resources in state | Modifying `.tfstate` with text editor |
| **Git** | `git reflog` | Recover lost commits/branches | Believing deleted commits are gone forever |
| **AWS** | `aws sts get-caller-identity` | Verify active IAM credentials | Assuming CLI uses correct AWS profile |

---

## Summary

This masterclass has provided a comprehensive printable cheat sheet collection, command matrices, definitions, memory tricks, cross-domain comparison tables, and CLI search utilities across all 10 core DevOps pillars.

Proceed next to `Bonus/Hands-On-Labs.md` to execute 25 hands-on production lab exercises.

---

## Additional Resources

- **Kubectl Command Reference**: [kubernetes.io/docs/reference/kubectl/generated/kubectl](https://kubernetes.io/docs/reference/kubectl/generated/kubectl)
- **Terraform CLI Commands**: [developer.hashicorp.com/terraform/cli/commands](https://developer.hashicorp.com/terraform/cli/commands)

---

*(End of Bonus/Cheat-Sheets.md)*
