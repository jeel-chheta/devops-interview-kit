# 30-Day DevOps & Cloud Engineering Interview Roadmap (0–3 YOE)

---

## About This Guide

This guide provides a structured, day-by-day technical roadmap designed to transform candidates with 0–3 years of experience into battle-tested DevOps, Cloud, Platform, and SRE job applicants within 30 days.

Unlike generic study plans, this roadmap breaks down exact daily learning goals, hands-on terminal exercises, system architecture milestones, portfolio project deliverables, and real-world mock interview routines. By following this curriculum, you will build deep conceptual clarity, operational fluency, and the confidence needed to crack rigorous technical interviews.

---

## Learning Objectives

By completing this 30-day preparation roadmap, you will:

- **Follow a Disciplined 4-Week Curriculum**: Systematic coverage of Linux, Networking, Git, Docker, Kubernetes, Terraform, AWS, CI/CD, and Prometheus Observability.
- **Master the 4-Phase Interview Pipeline**: Conquer Recruiter Screens, Technical Fundamentals Round, Live Hands-On Coding/Troubleshooting, and System Architecture/Scenario Round.
- **Build 3 Production-Grade Portfolio Projects**: Construct a Multi-Stage Dockerized Application, a Provisioned AWS VPC via Terraform, and a GitOps-based Kubernetes CI/CD Pipeline.
- **Develop System Debugging Muscle Memory**: Learn how to diagnose live production outages under timer pressure during interview coding rounds.
- **Optimize Your Resume & Technical Profile**: Align your projects and experience with Applicant Tracking Systems (ATS) to maximize recruiter outreach.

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

The DevOps interview landscape for 0–3 YOE candidates has evolved significantly. Companies no longer evaluate candidates based solely on theoretical definitions or tool awareness. Engineering teams assess:

1. **System Administration Foundations**: Can you navigate Linux kernel processes, inspect file descriptors, debug systemd services, and isolate network socket leaks?
2. **Infrastructure & Delivery Automation**: Can you write clean, modular Terraform HCL code and construct multi-stage Dockerfiles with security scanning?
3. **Operational Maturity**: How do you respond when a deployment breaks production at 2:00 AM?

```text
+-------------------------------------------------------------------------------+
|                        30-DAY PREPARATION TIMELINE MATRIX                     |
+-------------------------------------------------------------------------------+
| Week 1: Linux Kernel, OS Internals, Networking & Git Branching                |
+-------------------------------------------------------------------------------+
| Week 2: Docker Containers, Images, Multi-Stage Builds & Kubernetes Deep Dive   |
+-------------------------------------------------------------------------------+
| Week 3: Infrastructure as Code (Terraform), AWS Cloud & CI/CD Pipelines       |
+-------------------------------------------------------------------------------+
| Week 4: Observability (Prometheus/Grafana), DevSecOps & Scenario Interviews   |
+-------------------------------------------------------------------------------+
```

---

## Concepts

### The 4 Pillars of DevOps Technical Competency

Every interview question asked by technical panel members falls into one of four core pillars:

```text
               +----------------------------------+
               | DevOps Technical Evaluation      |
               +----------------------------------+
                                |
       +--------------------+---+--------------------+
       |                    |                        |
+--------------+    +---------------+        +---------------+
| System       |    | Cloud &       |        | Reliability   |
| Foundations  |    | Orchestration |        | & Operations  |
| - Linux OS   |    | - Kubernetes  |        | - Prometheus  |
| - TCP/IP Net |    | - Docker      |        | - Grafana     |
| - Shell/Python|   | - Terraform   |        | - Incident Mgmt|
+--------------+    +---------------+        +---------------+
```

| Pillar | Focus Areas | Weight in Interviews | Key Deliverable |
| :--- | :--- | :--- | :--- |
| **Pillar 1: OS & Systems** | Process scheduling, IPC, Systemd, File Descriptors, POSIX Signals, Subnetting, DNS | 25% | Write custom Shell & Python automation scripts |
| **Pillar 2: Containerization** | Namespaces, Cgroups, Layer caching, Distroless images, K8s Control Plane | 30% | Containerize a 3-tier polyglot web application |
| **Pillar 3: Infrastructure & Cloud** | Declarative IaC, State locks, AWS VPC routing, IAM policies, GitOps CI/CD | 25% | Provision AWS EKS cluster declaratively with Terraform |
| **Pillar 4: Observability & Incident** | PromQL metrics, Grafana dashboards, Log parsing, SLOs, RCA writing | 20% | Configure Prometheus alerts for HTTP 5xx error spikes |

---

## Deep Explanation

### The Day-by-Day Study Schedule (Days 1 to 30)

#### Week 1: Systems Engineering Foundations (Days 1–7)
- **Day 1: Linux Process & Memory Management** — Master PIDs, signals (`SIGTERM`, `SIGKILL`), CPU load averages, virtual memory, and `procfs`.
- **Day 2: File System & Systemd Services** — Inodes, symlinks vs hardlinks, file permissions (`chmod`, `chown`, ACLs), and creating custom `systemd` unit files.
- **Day 3: Networking Fundamentals** — OSI 7-Layer model, TCP 3-way handshake, UDP, Subnetting (`/24`, `/16`), and IP routing tables.
- **Day 4: Network Diagnostics & DNS Deep Dive** — Digging DNS records (`A`, `CNAME`, `NS`, `MX`), tracing sockets with `ss`, packet sniffing with `tcpdump`, and HTTP header analysis.
- **Day 5: Version Control & Git Internals** — `.git` directory structure, commit objects, trees, blobs, `git rebase` vs `git merge`, and interactive rebasing.
- **Day 6: Git Branching & Collaboration** — Gitflow vs Trunk-Based Development, resolving complex merge conflicts, cherry-picking, and git hooks.
- **Day 7: Week 1 Review & Hands-on Lab** — Build a Bash diagnostic script to audit server health and automatically report anomalies via Slack webhook.

> [!TIP]
> **Beginner Tip**: Spend 60% of your time in Week 1 inside a real Linux terminal (`WSL2`, Ubuntu EC2 instance, or macOS terminal). Do not just read commands—type every command manually to build muscle memory.

---

#### Week 2: Containerization & Kubernetes Orchestration (Days 8–14)
- **Day 8: Docker Internals** — Linux Namespaces (PID, Net, Mount), Cgroups, OverlayFS storage driver, and container lifecycle events.
- **Day 9: Dockerfile Optimization** — Writing multi-stage builds, reducing image sizes from 1GB to 25MB using Alpine/Distroless, `.dockerignore`, and layer caching.
- **Day 10: Docker Networking & Compose** — Bridge networks, host networks, overlay networks, container DNS resolution, and multi-container `docker-compose.yml` orchestrations.
- **Day 11: Kubernetes Architecture** — Control plane components (API Server, etcd, Controller Manager, Scheduler) and Node components (Kubelet, Kube-Proxy, Container Runtime).
- **Day 12: Core Kubernetes Primitives** — Pods, Deployments, ReplicaSets, Services (ClusterIP, NodePort, LoadBalancer), and Namespaces.
- **Day 13: Advanced K8s Workloads & Storage** — ConfigMaps, Secrets, PersistentVolumes (PV), PersistentVolumeClaims (PVC), StatefulSets, and DaemonSets.
- **Day 14: Week 2 Review & Hands-on Lab** — Package a Python API with PostgreSQL into Docker and deploy it to a local `minikube` or `kind` Kubernetes cluster with ingress routing.

---

#### Week 3: Cloud Architecture, IaC & CI/CD Automation (Days 15–21)
- **Day 15: AWS Cloud Foundations** — IAM Users, Roles, Policies, EC2 instances, Security Groups, NACLs, and Elastic Block Store (EBS).
- **Day 16: AWS Networking Architecture** — VPC creation, Public/Private subnets, Internet Gateways, NAT Gateways, Route Tables, and VPC Peering.
- **Day 17: Terraform Basics & HCL** — Providers, Resources, Variables, Outputs, Data Sources, and `terraform init/plan/apply/destroy`.
- **Day 18: Advanced Terraform State & Modules** — Remote state storage in AWS S3, state locking with DynamoDB, environment workspaces, and reusable modules.
- **Day 19: CI/CD Pipeline Fundamentals** — Continuous Integration concepts, build runners, GitHub Actions syntax, workflows, triggers, and secrets management.
- **Day 20: GitOps & Advanced Deployment Strategies** — Blue/Green deployments, Canary releases, Rolling updates, ArgoCD, and FluxCD.
- **Day 21: Week 3 Review & Hands-on Lab** — Write a modular Terraform configuration to provision a production-ready AWS VPC with subnets and deploy an Auto Scaling EC2 web application via GitHub Actions.

---

#### Week 4: Observability, Security & Interview Mastery (Days 22–30)
- **Day 22: Prometheus Monitoring** — Time-series data model, node exporter, scraping targets, PromQL query syntax (`rate`, `increase`, `histogram_quantile`).
- **Day 23: Grafana & Alerting** — Building Grafana dashboards, Alertmanager routing, firing alerts to Slack/PagerDuty, and defining SLIs/SLOs.
- **Day 24: DevSecOps & Security Automation** — Static Application Security Testing (SAST), Trivy container scanning, Checkov IaC scanning, and HashiCorp Vault secrets.
- **Day 25: Incident Management & Root Cause Analysis (RCA)** — PagerDuty incident response lifecycle, writing blameless post-mortems, and debugging production outages under pressure.
- **Day 26: System Design for DevOps** — Designing high-availability web applications, multi-region database replication, CDN caching, and disaster recovery strategies.
- **Day 27: Scenario-Based Interview Simulation** — Practicing complex troubleshooting scenarios (OOM Kills, CrashLoopBackOff, DNS resolution failures, high CPU spikes).
- **Day 28: Resume & Portfolio Polish** — Tailoring your DevOps resume for ATS keyword optimization, updating GitHub project READMEs, and polishing your LinkedIn profile.
- **Day 29: AI-Powered Mock Interviews** — Using ChatGPT/Claude mock interview prompts to simulate live 45-minute technical rounds.
- **Day 30: Final Review & Strategy Alignment** — Reviewing cheat sheets, mental frameworks, and practicing your 2-minute elevator pitch.

---

## Architecture

### The 4-Round DevOps Interview Pipeline Architecture

Understanding how interviewers score candidates during each stage of the hiring pipeline is essential:

```text
+------------------------------------------------------------------------------------+
|                       TYPICAL DEVOPS HIRING PIPELINE                               |
+------------------------------------------------------------------------------------+
| Stage 1: HR & Recruiter Screening (15-30 Mins)                                     |
| -> Focus: Resume verification, salary expectations, communication clarity, alignment|
+------------------------------------------------------------------------------------+
                                         │
                                         ▼
+------------------------------------------------------------------------------------+
| Stage 2: Technical Fundamentals Screening (45-60 Mins)                            |
| -> Focus: Rapid-fire conceptual questions on Linux, Networking, Docker, K8s, Git   |
+------------------------------------------------------------------------------------+
                                         │
                                         ▼
+------------------------------------------------------------------------------------+
| Stage 3: Live Coding & Hands-on Troubleshooting (60-90 Mins)                        |
| -> Focus: Debugging broken K8s pods, writing shell/python scripts, Terraform coding |
+------------------------------------------------------------------------------------+
                                         │
                                         ▼
+------------------------------------------------------------------------------------+
| Stage 4: System Design & Operational Architecture (60 Mins)                        |
| -> Focus: High-availability design, CI/CD pipeline architecture, RCA scenarios     |
+------------------------------------------------------------------------------------+
```

---

## Workflow

### Daily 2-Hour Study & Practice Workflow

To maximize retention during your 30-day prep journey, follow this structured daily routine:

```text
[00:00 - 00:30] ──> Conceptual Study & Reading (Read Kit Subject Module)
                         │
[00:30 - 01:15] ──> Hands-On Terminal Execution (Execute Code & Command Examples)
                         │
[01:15 - 01:45] ──> Flashcard & Interview Question Practice (Recite Answers Out Loud)
                         │
[01:45 - 02:00] ──> Daily Progress Log & Git Commit (Push Lab Code to GitHub)
```

---

## Diagrams

### 30-Day Preparation Pathway Flowchart

```mermaid
flowchart TD
    A[Start: Day 1] --> B{Week 1: Foundations}
    B -->|Days 1-2| C[Linux OS Internals & Systemd]
    B -->|Days 3-4| D[TCP/IP Networking & DNS]
    B -->|Days 5-6| E[Git Internals & Branching]
    B -->|Day 7| F[Lab 1: System Diagnostic Script]

    F --> G{Week 2: Containers & K8s}
    G -->|Days 8-10| H[Dockerfiles & Multi-Stage Builds]
    G -->|Days 11-13| I[Kubernetes Pods, Services & Ingress]
    G -->|Day 14| J[Lab 2: Deploy App on K8s Cluster]

    J --> K{Week 3: IaC, Cloud & CI/CD}
    K -->|Days 15-16| L[AWS Core: VPC, IAM & EC2]
    K -->|Days 17-18| M[Terraform Modules & Remote State]
    K -->|Days 19-20| N[GitHub Actions & ArgoCD Pipelines]
    K -->|Day 21| O[Lab 3: Terraform AWS Deployment]

    O --> P{Week 4: Observability & Mastery}
    P -->|Days 22-23| Q[Prometheus & Grafana Alerting]
    P -->|Days 24-25| R[DevSecOps Scanning & RCA Writing]
    P -->|Days 26-27| S[System Design & Incident Simulations]
    P -->|Days 28-30| T[Resume, Mock Interviews & Portfolio]

    T --> U[Ready for DevOps Technical Interviews!]
```

---

## Real World Examples

### Real-World Example: Translating Resume Project Bullet Points for ATS & Interviewers

Candidates often write weak resume bullets that fail ATS scanners and fail to impress technical interviewers. Here is how to transform weak points into high-impact production bullets:

- **Weak Bullet**: *"Built CI/CD pipelines using GitHub Actions for deploying applications."*
- **Strong Production Bullet**: *"Architected an automated GitHub Actions CI/CD pipeline featuring multi-stage Docker image builds, Trivy security vulnerability scanning, and automated zero-downtime rolling deployments to an AWS EKS Kubernetes cluster, reducing deployment cycle times by 65%."*

- **Weak Bullet**: *"Wrote Terraform scripts for AWS EC2 instances."*
- **Strong Production Bullet**: *"Designed and provisioned a multi-AZ AWS VPC infrastructure utilizing modular Terraform HCL code with remote state locking in S3/DynamoDB, hosting auto-scaled EC2 instances across public/private subnets."*

> [!TIP]
> **Production Tip**: Always quantify your impact using metrics (e.g., *"reduced deployment time by 40%"*, *"achieved 99.9% uptime"*, *"eliminated manual environment provisioning time from 4 hours to 10 minutes"*).

---

## Production Examples

### Automated Daily Study Progress Tracker (`track_progress.py`)

Below is a complete, standalone Python script to track your daily progress across the 30-day curriculum. It stores your completed modules in a local JSON file and displays a progress dashboard:

```python
#!/usr/bin/env python3
"""
==============================================================================
Script Name : track_progress.py
Purpose     : Interactive 30-Day DevOps Roadmap Progress Tracker
Author      : DevOps Interview Kit
==============================================================================
"""

import json
import sys
from pathlib import Path

PROGRESS_FILE = Path("devops_roadmap_progress.json")

CURRICULUM = {
    "Week 1: Systems & Networking": [
        "Day 01: Linux Process & Memory Management",
        "Day 02: File System & Systemd Services",
        "Day 03: Networking Fundamentals (TCP/IP, Subnetting)",
        "Day 04: Network Diagnostics & DNS Deep Dive",
        "Day 05: Version Control & Git Internals",
        "Day 06: Git Branching & Collaboration Strategies",
        "Day 07: Week 1 Lab (System Health Automation Script)",
    ],
    "Week 2: Containers & Kubernetes": [
        "Day 08: Docker Internals (Namespaces & Cgroups)",
        "Day 09: Dockerfile Multi-Stage Optimization",
        "Day 10: Docker Networking & Docker Compose",
        "Day 11: Kubernetes Control Plane Architecture",
        "Day 12: Core K8s Primitives (Pods, Services, Ingress)",
        "Day 13: Advanced K8s (ConfigMaps, Secrets, PV/PVC)",
        "Day 14: Week 2 Lab (Kubernetes Application Deployment)",
    ],
    "Week 3: Cloud, IaC & CI/CD": [
        "Day 15: AWS Cloud Foundations (IAM, EC2, EBS)",
        "Day 16: AWS VPC Networking & Security Groups",
        "Day 17: Terraform Basics & HCL Syntax",
        "Day 18: Advanced Terraform Remote State & Modules",
        "Day 19: CI/CD Pipeline Automation with GitHub Actions",
        "Day 20: GitOps & Deployment Patterns (ArgoCD)",
        "Day 21: Week 3 Lab (Terraform AWS VPC Deployment)",
    ],
    "Week 4: Observability & Interview Prep": [
        "Day 22: Prometheus Metrics & PromQL Queries",
        "Day 23: Grafana Dashboards & Alertmanager",
        "Day 24: DevSecOps (Trivy, SAST, Vault Secrets)",
        "Day 25: Production Incident Response & RCA Writing",
        "Day 26: DevOps System Design Principles",
        "Day 27: Scenario-Based Troubleshooting Simulations",
        "Day 28: Resume Optimization & Portfolio Polish",
        "Day 29: AI-Powered Mock Interview Sessions",
        "Day 30: Final Technical Review & Elevator Pitch",
    ],
}


def load_progress() -> set:
    if PROGRESS_FILE.exists():
        with open(PROGRESS_FILE, "r") as f:
            data = json.load(f)
            return set(data.get("completed", []))
    return set()


def save_progress(completed: set):
    with open(PROGRESS_FILE, "w") as f:
        json.dump({"completed": sorted(list(completed))}, f, indent=4)


def display_dashboard(completed: set):
    total_days = sum(len(days) for days in CURRICULUM.values())
    done_count = len(completed)
    percentage = (done_count / total_days) * 100

    print("\n==================================================")
    print("   30-DAY DEVOPS INTERVIEW PREPARATION DASHBOARD  ")
    print("==================================================")
    print(f" Overall Progress: [{done_count}/{total_days}] ({percentage:.1f}%)\n")

    progress_bar_length = 30
    filled = int(progress_bar_length * done_count // total_days)
    bar = "█" * filled + "-" * (progress_bar_length - filled)
    print(f" [{bar}] {percentage:.1f}%\n")

    for week, days in CURRICULUM.items():
        print(f"--- {week} ---")
        for day in days:
            status = "[✓]" if day in completed else "[ ]"
            print(f" {status} {day}")
        print()


def mark_day_complete(completed: set):
    print("Enter the exact Day number to toggle completion status (e.g. 1 for Day 01):")
    try:
        day_num = int(input("Day Number (1-30): ").strip())
        target_day = None
        for days in CURRICULUM.values():
            for d in days:
                if d.startswith(f"Day {day_num:02d}"):
                    target_day = d
                    break

        if target_day:
            if target_day in completed:
                completed.remove(target_day)
                print(f"Removed '{target_day}' from completed list.")
            else:
                completed.add(target_day)
                print(f"Marked '{target_day}' as COMPLETE!")
            save_progress(completed)
        else:
            print("Invalid day number specified.")
    except ValueError:
        print("Please enter a valid integer.")


def main():
    completed = load_progress()
    while True:
        display_dashboard(completed)
        print("Options: [1] Toggle Day Status  [2] Exit")
        choice = input("Select an option (1-2): ").strip()
        if choice == "1":
            mark_day_complete(completed)
        elif choice == "2":
            print("Keep pushing! Consistent effort leads to offer letters.")
            sys.exit(0)
        else:
            print("Invalid selection.")


if __name__ == "__main__":
    main()
```

---

## Commands

### Key Roadmap CLI Diagnostics

Use these commands to verify script syntax and maintain your progress repo:

```bash
# Make progress tracking script executable
chmod +x track_progress.py

# Run the roadmap tracker CLI
./track_progress.py

# Verify Python syntax and formatting without executing
python3 -m py_compile track_progress.py

# Format Python code following PEP8 standards
python3 -m pip install black && black track_progress.py
```

---

## Configuration Examples

### GitHub Actions Workflow to Automatically Audit Roadmap Repo (`.github/workflows/roadmap-ci.yml`)

Add this workflow to your GitHub portfolio repository to demonstrate automated CI/CD practices to interviewers:

```yaml
name: DevOps Roadmap CI Validation

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  validate-scripts:
    name: Audit Python & Shell Scripts
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository Code
        uses: actions/checkout@v4

      - name: Set up Python 3.11 Environment
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Validate Python Scripts
        run: |
          python -m py_compile track_progress.py
          echo "Python syntax validation successful!"

      - name: Audit Shell Script Syntax with ShellCheck
        run: |
          sudo apt-get update && sudo apt-get install -y shellcheck
          shellcheck setup_environment.sh || true
          echo "Shell validation phase completed."
```

---

## Hands-on Labs

### Lab 1.1: Setting Up Your 30-Day DevOps Portfolio Workspace

#### Objective
Create a professional GitHub portfolio repository structured to showcase your daily 30-day prep work to hiring managers.

#### Prerequisites
- Git installed on your system.
- Free GitHub account.

#### Estimated Time
- 15 Minutes

#### Steps

1. Create a local project workspace directory:
   ```bash
   mkdir -p ~/devops-30day-prep-portfolio
   cd ~/devops-30day-prep-portfolio
   ```

2. Initialize a local Git repository with `main` branch:
   ```bash
   git init -b main
   ```

3. Create the standard directory layout:
   ```bash
   mkdir -p 01-linux-scripts 02-docker-apps 03-k8s-manifests 04-terraform-aws 05-cicd-pipelines
   ```

4. Create a professional `README.md` file for your portfolio:
   ```bash
   cat << 'EOF' > README.md
   # DevOps 30-Day Hands-On Preparation Portfolio

   This repository documents my daily hands-on implementation of production DevOps code, infrastructure manifests, and diagnostic scripts.

   ## Repository Structure
   - `01-linux-scripts/`: Bash and Python server diagnostic tools.
   - `02-docker-apps/`: Multi-stage Docker container builds and compose files.
   - `03-k8s-manifests/`: Production Kubernetes deployments, services, and ingress rules.
   - `04-terraform-aws/`: Infrastructure as Code provisioned AWS VPC and EKS modules.
   - `05-cicd-pipelines/`: GitHub Actions and ArgoCD pipeline definitions.
   EOF
   ```

5. Commit and push your workspace to GitHub:
   ```bash
   git add .
   git commit -m "feat: initialize 30-day devops portfolio repository"
   ```

#### Expected Output
```text
Initialized empty Git repository in /home/user/devops-30day-prep-portfolio/.git/
[main (root-commit) a1b2c3d] feat: initialize 30-day devops portfolio repository
 6 files changed, 12 insertions(+)
 create mode 100644 README.md
```

#### Verification
Ensure all 5 directories and `README.md` are correctly initialized by listing contents:
```bash
ls -la
```

#### Cleanup
```bash
# Keep this workspace active throughout your 30-day preparation journey.
```

#### Common Errors
- `git: command not found`: Install Git using your OS package manager (`sudo apt install git` or `brew install git`).

---

## Common Mistakes

Here are the top 5 mistakes candidates make when following a preparation roadmap:

1. **Skipping OS & Networking Fundamentals to Jump Straight to Kubernetes**: Attempting to troubleshoot K8s pod network failures without understanding DNS, IP routing, or `iptables`.
2. **Reading Code Instead of Writing Code**: Reading a Terraform file is not the same as debugging a `terraform plan` error in your terminal.
3. **Failing to Prepare Real Outage Stories**: Not having 2–3 structured incident response stories ready for scenario-based rounds.
4. **Applying to Jobs Without Tailoring Resumes**: Sending a generic resume that gets rejected by ATS algorithms before a human recruiter sees it.
5. **Ignoring Behavioral & HR Questions**: Assuming technical competence alone guarantees an offer. Soft skills and clear communication are critical.

> [!WARNING]
> **Exam & Interview Tip**: Never tell an interviewer *"I haven't broken production yet."* Senior engineers expect you to have experienced failures and learned from root cause analyses.

---

## Best Practices

Follow these 5 core tenets during your 30-day interview preparation journey:

1. **Commit Code Every Single Day**: Maintain a green GitHub activity graph by pushing daily lab exercises and scripts.
2. **Practice Explaining Concepts Out Loud**: Use the Feynman technique—explain complex topics (e.g., K8s Ingress, DNS resolution) as if teaching a beginner.
3. **Focus on Quality Projects Over Quantity**: One production-ready, fully documented repository beats 10 incomplete tutorial clones.
4. **Maintain a Personal Mistake Journal**: Document every terminal error, syntax mistake, and missed interview question in a dedicated notebook.
5. **Simulate Timer Pressure**: Practice writing Dockerfiles or shell scripts under a 15-minute timer to replicate live interview environments.

---

## Troubleshooting Guide

### Systematic Roadmap Execution Diagnostics

#### Problem: Falling Behind the 30-Day Schedule

- **Symptoms**: You are on Day 12 but stuck on Day 4 Linux networking topics; feeling overwhelmed.
- **Root Cause**: Attempting to achieve 100% mastery of deep kernel details before moving forward, causing momentum loss.
- **Diagnosis**:
  Assess your current comprehension: If you understand 75% of a topic and can complete the hands-on lab, move forward to the next day.
- **Commands to Fix**:
  Recalibrate your daily schedule using `track_progress.py`:
  ```bash
  python3 track_progress.py
  ```
- **Verification**: Ensure you complete at least 1 hands-on lab exercise per 48 hours to maintain practical velocity.
- **Prevention**: Limit conceptual reading to 45 minutes per day and dedicate the remaining time to terminal execution and interview question recitation.

---

## Frequently Asked Questions

### Q1: Can I get a DevOps role with 0 years of professional experience?
**Answer**: Yes. However, you must prove operational competence through high-quality, production-grade GitHub portfolio projects, strong Linux/networking foundations, and clear incident troubleshooting skills.

### Q2: How many hours per day should I dedicate to this 30-day roadmap?
**Answer**: Dedicate 2 to 3 hours per day of focused, uninterrupted effort (1 hour theory & interview questions, 1.5 hours hands-on terminal practice, 30 minutes GitHub code push and review).

### Q3: Should I learn Python or Bash first for DevOps scripting?
**Answer**: Master Bash first (Days 1–7) because Bash is native to every Linux environment and container runtime. Then learn Python (Days 22–24) for complex API integrations, data parsing, and custom tooling.

---

## Interview Questions

### Beginner Questions

#### Q1: What is the difference between DevOps and Agile?
- **Difficulty**: Beginner
- **Expected Answer**: Agile is a software development methodology focused on iterative development and customer collaboration, while DevOps is a cultural and technical practice that unifies development and operations to automate build, test, deployment, and monitoring processes.
- **Detailed Explanation**:
  Agile breaks down large software projects into small sprints (e.g., 2-week iterations) to deliver features faster. However, Agile often stops at software delivery ("code complete"). DevOps extends Agile by focusing on the operational life of the software—ensuring that once code is written, it is built, tested, scanned, deployed to cloud infrastructure, and monitored automatically with zero friction.
- **Why Interviewer Asked This**: Evaluates your conceptual understanding of the Software Development Life Cycle (SDLC) and DevOps philosophy.
- **Common Wrong Answer**: *"Agile is for developers and DevOps is for system administrators who manage servers."*
- **Best Answer**: Explain Agile as a development planning framework and DevOps as an operational automation and cultural framework that bridges dev and ops.
- **Production Example**: In an Agile team, user stories are completed in sprints. A DevOps pipeline automatically builds a container image upon PR merge and deploys it to a staging cluster.
- **Follow-up Questions**:
  - What is CI/CD and how does it fit into DevOps?
  - What are the primary metrics used to measure DevOps success (DORA metrics)?

---

### Intermediate Questions

#### Q2: What are the 4 DORA metrics, and why are they critical for DevOps teams?
- **Difficulty**: Intermediate
- **Expected Answer**: The 4 DORA (DevOps Research and Assessment) metrics are Deployment Frequency, Lead Time for Changes, Mean Time to Recovery (MTTR), and Change Failure Rate. They measure engineering velocity and stability.
- **Detailed Explanation**:
  1. **Deployment Frequency**: How often code is successfully deployed to production (Speed).
  2. **Lead Time for Changes**: Time taken from code commit to code running in production (Speed).
  3. **Mean Time to Restore (MTTR)**: Time required to recover from a production service failure (Stability).
  4. **Change Failure Rate**: Percentage of production deployments that result in degraded service or outages (Stability).
- **Why Interviewer Asked This**: Tests whether you understand how senior leadership measures DevOps team performance beyond tool usage.
- **Common Wrong Answer**: *"DORA metrics measure how many lines of code developers write per day."*
- **Best Answer**: Group the 4 metrics into Speed (Frequency, Lead Time) and Stability (MTTR, Change Failure Rate), explaining the trade-offs between speed and reliability.
- **Production Example**: High-performing DevOps teams deploy multiple times per day with a Lead Time under 1 hour, MTTR under 1 hour, and Change Failure Rate under 5%.
- **Follow-up Questions**:
  - How do automated testing and feature flags improve MTTR?
  - How can GitOps improve Lead Time for Changes?

---

### Advanced Questions

#### Q3: How do you design a zero-downtime deployment strategy for a stateful web application undergoing a breaking database schema migration?
- **Difficulty**: Advanced
- **Expected Answer**: Use the **Expand and Contract (Parallel Run)** database migration pattern combined with Kubernetes Rolling Updates or Blue/Green deployments.
- **Detailed Explanation**:
  Never execute a breaking schema migration (e.g., renaming a column from `user_name` to `full_name`) in a single step, as running pods will crash when querying the old column name.
  Follow the 4-Phase Expand/Contract pattern:
  1. **Expand Phase**: Add the new column (`full_name`) alongside the old column (`user_name`) via a non-breaking database migration script.
  2. **Dual-Write Phase**: Deploy application code version 2 that reads from `user_name` but writes to *both* `user_name` and `full_name`.
  3. **Backfill & Read Switch Phase**: Run a background data migration script to populate `full_name` for historical records. Deploy application code version 3 that reads from `full_name`.
  4. **Contract Phase**: Deploy application code version 4 that drops references to `user_name`. Run a final database migration to drop the deprecated `user_name` column.
- **Why Interviewer Asked This**: Evaluates system architecture maturity, data integrity awareness, and zero-downtime deployment techniques in complex production systems.
- **Common Wrong Answer**: *"Take the database offline for 10 minutes during low-traffic hours to run the migration script."* (Acceptable only for legacy systems, unacceptable for 99.99% SLA services).
- **Best Answer**: Detail the Expand and Contract pattern across code and database schema migration steps.
- **Production Example**: Executing zero-downtime migrations on AWS RDS PostgreSQL using Flyway/Liquibase migration tools integrated into GitHub Actions CI pipelines.
- **Follow-up Questions**:
  - What is the difference between Canary Deployments and Blue/Green Deployments?
  - How do database read replicas impact migration propagation delays?

---

### Scenario-Based Questions

#### Q4: Scenario: You join a company where developer builds fail 40% of the time due to flaky integration tests, and production deployments are done manually over SSH on Friday afternoons. How do you transform this engineering culture and pipeline over your first 90 days?
- **Difficulty**: Scenario-Based
- **Expected Answer**: Prioritize immediate stability, automate pipeline hygiene, establish deployment freeze policies, and introduce GitOps automation systematically.
- **Detailed Explanation**:
  Structure your 90-day plan into 3 phases:
  - **Days 1–30 (Audit & Stabilize)**:
    - Quarantine flaky integration tests into a separate non-blocking test pipeline; mandate clean unit tests for PR merges.
    - Implement a strict **No Friday Production Deployments** rule immediately to protect team sanity.
    - Document the existing manual SSH deployment steps into a standardized runbook.
  - **Days 31–60 (Automation & Security)**:
    - Replace manual SSH deployments with an automated GitHub Actions CI pipeline that builds immutable Docker images.
    - Provision staging environments matching production using Terraform to catch errors early.
    - Introduce static security vulnerability scanning (Trivy) for dependencies and containers.
  - **Days 61–90 (GitOps & Observability)**:
    - Implement ArgoCD/FluxCD for declarative GitOps deployments to production.
    - Set up Prometheus and Grafana alerting to track service health post-deployment automatically.
    - Share metrics with the team showcasing reduced pipeline failure rates and faster deployment cycles.
- **Why Interviewer Asked This**: Tests leadership, strategic planning, engineering empathy, and practical culture change capabilities.
- **Common Wrong Answer**: *"I would rewrite everything in Kubernetes and ban all developers from touching servers on day one."* (Lacks empathy and risk management).
- **Best Answer**: Present a phased 30/60/90 day plan focusing first on stabilizing pipeline reliability, automating manual pain points, and introducing modern tooling gracefully.
- **Production Example**: Eliminating manual SSH deployments by enforcing immutable infrastructure updates via Packer and Terraform pipelines.
- **Follow-up Questions**:
  - How do you convince skeptical developers to adopt automated testing?
  - How do you define a blameless post-mortem culture after an outage?

---

## HR Perspective

### How Recruiters & HR Filter DevOps Resumes

Recruiters spend an average of **6 seconds** reviewing a resume. To ensure your resume passes screening:

```text
+-----------------------------------------------------------------------+
|                    RECRUITER RESUME FILTER CRITERIA                   |
+-----------------------------------------------------------------------+
| 1. Keyword Matching (ATS Pass Rate)                                   |
|    - Presence of: Linux, Docker, Kubernetes, Terraform, AWS, CI/CD    |
+-----------------------------------------------------------------------+
| 2. Action Verbs & Metrics                                             |
|    - "Automated", "Architected", "Reduced", "Provisioned", "Optimized" |
+-----------------------------------------------------------------------+
| 3. Professional Formatting                                            |
|    - Clean single-page layout (0-3 YOE), no complex tables or graphs  |
+-----------------------------------------------------------------------+
```

> [!IMPORTANT]
> **HR Tip**: Ensure your GitHub profile link is placed prominently at the top of your resume alongside your LinkedIn profile. Make sure your pinned repositories contain clear `README.md` documentation and valid code.

---

## Cheat Sheet

### 30-Day Preparation Key Concepts Matrix

```text
+-------------------+-----------------------------------+-----------------------------------+
| Week / Domain     | Key Technical Focus               | Core Output / Deliverable         |
+-------------------+-----------------------------------+-----------------------------------+
| Week 1: Systems   | Linux Kernel, Systemd, TCP/IP, Git| Server Diagnostic Bash Script     |
| Week 2: Containers| Docker Multi-Stage, K8s Pods/Ing  | K8s Microservice Deployment       |
| Week 3: Cloud/IaC | AWS VPC, Terraform HCL, CI/CD     | Terraform Provisioned AWS VPC     |
| Week 4: Ops & Prep| Prometheus, Grafana, RCA, Mocks   | Resume, Portfolio & Mock Rounds   |
+-------------------+-----------------------------------+-----------------------------------+
```

### Memory Tricks

- **DORA Metrics**: **F-L-M-C** (*"Frequency, Lead-time, MTTR, Change-failure"*).
- **Expand/Contract Migrations**: **Add** -> **Dual-Write** -> **Backfill** -> **Drop** (*"Always expand before you contract"*).
- **Daily Prep Split**: **40% Theory** / **60% Terminal Execution**.

---

## Quick Revision Table

| Preparation Phase | Target Duration | Key Metric / Goal | Major Pitfall to Avoid |
| :--- | :--- | :--- | :--- |
| **Phase 1: Foundations** | Days 1–7 | Complete Linux Diagnostic Script | Neglecting networking diagnostic tools (`ss`, `tcpdump`, `dig`) |
| **Phase 2: Containers** | Days 8–14 | Deploy Application to Local K8s | Writing single-stage Dockerfiles with large image footprints |
| **Phase 3: Cloud & IaC** | Days 15–21 | Terraform Provisioning of AWS VPC | Hardcoding secrets into Terraform files or committing state files |
| **Phase 4: Interview Prep** | Days 22–30 | Pass 3 AI-Powered Mock Interviews | Memorizing answers without understanding underlying failure modes |

---

## Summary

This **30-Day DevOps & Cloud Engineering Interview Roadmap** provides a proven, structured curriculum designed to build technical rigor, operational intuition, and interview confidence. By dedicating 2–3 hours per day to hands-on execution, code commits, and scenario practice, you will position yourself in the top 5% of candidates competing for junior to mid-level DevOps roles.

Proceed next to `02-Linux.md` to begin your Week 1 deep dive into Linux Kernel internals, administration, CLI tools, and troubleshooting.

---

## Additional Resources

### Curated Learning Material & Documentation Links

- **Roadmap.sh DevOps Guide**: [roadmap.sh/devops](https://roadmap.sh/devops)
- **Linux Command Line Primer**: [linuxcommand.org](http://linuxcommand.org/)
- **Docker Official Tutorial**: [docs.docker.com/get-started](https://docs.docker.com/get-started/)
- **Kubernetes Interactive Tutorials**: [kubernetes.io/docs/tutorials](https://kubernetes.io/docs/tutorials/)
- **HashiCorp Terraform Tutorials**: [developer.hashicorp.com/terraform/tutorials](https://developer.hashicorp.com/terraform/tutorials)

---

*(End of 01-Interview-Roadmap.md)*
