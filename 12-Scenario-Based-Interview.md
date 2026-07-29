# Enterprise DevOps, SRE & Cloud Production Incident Troubleshooting Masterclass (0–3 YOE)

---

## About This Guide

This guide is an enterprise-grade masterclass on real-world production incident response, systemic root cause analysis (RCA), and scenario-based technical interviews used by FAANG-level organizations (Amazon, Google, Netflix, Microsoft, Apple), enterprise tech giants (Oracle, Cisco, VMware, IBM), top consultancy firms (Deloitte, Accenture, TCS, Infosys), and high-growth startups.

Designed specifically for candidates with 0–3 years of experience preparing for DevOps, Site Reliability Engineering (SRE), Cloud, and Platform Engineering interviews, this module contains zero superficial theory. It simulates real 2:00 AM production outages across 10 critical technical domains: Linux OS, Computer Networking, Version Control, Docker Containers, Kubernetes Clusters, Terraform IaC, AWS Cloud, CI/CD Delivery Pipelines, Prometheus Observability, and DevSecOps Security Breaches.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Master the Senior Troubleshooting Framework**: Apply the 5-Step Systematic Diagnostic Hierarchy (Identify & Isolate -> System Telemetry -> Connectivity -> Execution Tracing -> Fix & Verify) under high-pressure interview conditions.
- **Triage Complex Production Outages**: Debug live failure scenarios including OOM Killer panics, inode exhaustion, TCP SYN floods, DNS resolution timeouts, Docker container crash loops, Kubernetes `CrashLoopBackOff`, stale Terraform state locks, AWS IAM policy denials, CI/CD pipeline failures, and high-cardinality metric blowouts.
- **Formulate Senior-Level Interview Responses**: Present structured diagnostic playbooks complete with exact CLI commands, un-truncated system logs, verified root causes, fixes, prevention strategies, and responses to interviewer follow-up questions.
- **Build Incisive Operational Intuition**: Understand how failure in one layer (e.g. database connection pool exhaustion) cascades into upstream failure modes (Lambda timeouts, HTTP 504 Gateway Timeouts, ALB unhealthy target deregistration).
- **Ace Live Troubleshooting & Scenario Rounds**: Confidently navigate open-ended incident management interview rounds for 0–3 YOE engineering roles.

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

In senior DevOps and SRE interviews, candidate evaluation centers on **Operational Rigor** and **Methodical Triage**.

```text
+-----------------------------------------------------------------------+
|                 SYSTEMIC INCIDENT TROUBLESHOOTING FRAMEWORK           |
+-----------------------------------------------------------------------+
| Step 1: Identify & Isolate (Symptoms & Impact Area)                   |
| - Inspect HTTP Status Codes, error logs, user-reported behavior       |
+-----------------------------------------------------------------------+
| Step 2: System Telemetry Audit (Resource Bottlenecks)                  |
| - Inspect CPU, RAM, Disk I/O Wait, File Descriptors, Network Sockets   |
+-----------------------------------------------------------------------+
| Step 3: Network & Dependency Connectivity                             |
| - Trace DNS resolution, Security Groups, Firewalls, TCP handshakes     |
+-----------------------------------------------------------------------+
| Step 4: Execution Tracing & Root Cause Isolation                      |
| - Inspect strace, journalctl, container logs, stack traces             |
+-----------------------------------------------------------------------+
| Step 5: Apply Minimal Fix, Verify & Document Prevention (RCA)          |
| - Apply config/code patch, confirm alert clears, write post-mortem    |
+-----------------------------------------------------------------------+
```

Senior interviewers rarely care if you have memorized every flag of `kubectl` or `aws`. They evaluate *how* you think when hit with an ambiguous problem: Do you panic and randomly restart servers? Or do you systematically isolate variables from the network edge down to the kernel?

---

## Concepts

### The 10 Core Production Incident Domains

```text
               +----------------------------------+
               | PRODUCTION INCIDENT DOMAINS      |
               +----------------------------------+
                                |
     +--------------------------+--------------------------+
     |                          |                          |
+----+-------------+   +--------+---------+   +------------+----+
| 1. Linux OS      |   | 2. Networking    |   | 3. Version Control|
| - Disk / OOM     |   | - DNS / Latency  |   | - Merge / Reflog  |
+------------------+   +------------------+   +-------------------+
| 4. Docker        |   | 5. Kubernetes    |   | 6. Terraform IaC  |
| - Exit 137 / Cgroups | CrashLoop / HPA  |   | - State / Drift   |
+------------------+   +------------------+   +-------------------+
| 7. AWS Cloud     |   | 8. CI/CD Delivery|   | 9. Observability  |
| - IAM / Security |   | - Pipeline Fail  |   | - PromQL / Loki   |
+------------------+   +------------------+   +-------------------+
                       | 10. Security     |
                       | - Leaked Secrets |
                       +------------------+
```

---

## Deep Explanation

### Standard Scenario Investigation Template

Every scenario in this masterclass adheres to a strict 13-part analytical framework:

1. **Problem Statement**: The exact production alert or symptom presented by the interviewer.
2. **Symptoms**: Observable user-facing and system-level metrics.
3. **Investigation**: Step-by-step diagnostic reasoning.
4. **Commands Used**: Exact terminal CLI diagnostic commands executed.
5. **Logs**: Un-truncated log output from system/container daemons.
6. **Diagnosis**: Intermediate analytical finding.
7. **Root Cause**: The verified underlying failure mechanism.
8. **Solution**: Actionable remediation steps and code/config fixes.
9. **Verification**: Command to confirm the system has returned to a healthy state.
10. **Prevention**: Architectural safeguards to ensure the outage never recurs.
11. **Interviewer's Follow-up Questions**: Technical drill-down questions asked by senior interviewers.
12. **Production Best Practices**: Senior-level operational tenets.

---

## Architecture

### Incident Response Decision Tree Architecture

```mermaid
graph TD
    Alert[Incoming Outage Alert / User Complaint] --> CheckHTTP{HTTP Status Code?}
    
    CheckHTTP -->|502 Bad Gateway| CheckBackend[Check Proxy to App Pod TCP Connectivity]
    CheckHTTP -->|504 Gateway Timeout| CheckAppPerf[Check App CPU / DB Query Latency]
    CheckHTTP -->|500 Internal Error| CheckAppLogs[Check Application Log Stack Trace]
    CheckHTTP -->|403 Forbidden| CheckAuth[Check IAM Policy / TLS / Security Group]

    CheckBackend -->|Connection Refused| FixAppPort[Fix App Listening Port / TargetPort]
    CheckAppPerf -->|High DB Query Time| FixDBIndex[Add DB Index / Connection Pool]
    CheckAppLogs -->|Null Pointer / Missing Config| FixConfigMap[Apply Missing ConfigMap / Environment Var]
    CheckAuth -->|Explicit Deny| FixIAM[Attach Valid IAM Role / Update S3 Bucket Policy]
```

---

## Real World Examples

### Domain 1: Linux OS Production Scenarios

#### Scenario 1.1: Production Server Load Average = 45 on an 8-Core System with Low CPU Utilization

##### Problem Statement
An alerting system triggers a critical PagerDuty alert for an AWS EC2 instance: `Load Average 45.2 on 8-Core CPU server`. However, checking top shows CPU user% is only 4% and sys% is 2%.

##### Symptoms
- Server response times are extremely sluggish.
- Interactive SSH commands (`ls`, `cat`) hang for 10-15 seconds before returning.
- CPU idle time is 88%.

##### Investigation
1. Connect via SSH and run `uptime` to confirm load average:
   ```bash
   uptime
   # 10:15:02 up 45 days, 1-min load average: 45.20, 5-min: 42.10, 15-min: 38.50
   ```
2. Run `vmstat 1 5` to inspect process scheduling states and I/O wait:
   ```bash
   vmstat 1 5
   ```

##### Commands Used
```bash
vmstat 1 5
iostat -xz 1 5
ps aux | awk '{if ($8 ~ /D/) print $0}'
cat /proc/4819/stack
```

##### Logs
```text
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1 42      0 481020  12040 891040    0    0 85920     0 4892 9182  4  2  8 86  0
```

##### Diagnosis
Column `b` (blocked processes) shows **42 processes** trapped in `Uninterruptible Sleep (D)` state. Column `wa` (I/O wait) is at **86%**. Processes are waiting for block storage I/O completion rather than CPU clock cycles.

##### Root Cause
An automated backup script was attempting to write a 500GB database dump to a mounted AWS EBS volume (`/dev/sdb`) attached as `gp2` with exhausted I/O Credit Balance, capping IOPS at 100 IOPS and causing 450ms wait latency per block operation.

##### Solution
1. Terminate the backup job process gracefully or dismount volume lazily:
   ```bash
   sudo pkill -15 -f "pg_dump"
   ```
2. Modify the EBS volume type from `gp2` to `gp3` online with provisioned 3,000 IOPS and 125 MB/s throughput:
   ```bash
   aws ec2 modify-volume --volume-id vol-0123456789abcdef0 --volume-type gp3 --iops 3000 --throughput 125
   ```

##### Verification
Verify load average drops below 4.0 within 5 minutes:
```bash
uptime && iostat -xz 1 2
```

##### Prevention
- Migrate to `gp3` EBS volumes globally.
- Configure AWS CloudWatch alarms for EBS `VolumeQueueLength` and `BurstBalance`.

##### Interviewer's Follow-up Questions
- **Q**: Can `kill -9` terminate a process trapped in `D` state?
- **A**: No. In `D` state, the process is sleeping inside a kernel device driver system call. The kernel ignores signals to prevent filesystem corruption.

##### Production Best Practices
- Never execute unthrottled disk backup operations during peak business hours.

---

### Domain 2: Kubernetes Outage Scenarios

#### Scenario 2.1: Kubernetes Pod Trapped in `CrashLoopBackOff` with Exit Code 137 (`OOMKilled`)

##### Problem Statement
A critical Payment Service microservice in Kubernetes is crashing continuously: `pod/payment-service-7f9b8c-x492 0/1 CrashLoopBackOff (Restart Count: 14)`.

##### Symptoms
- User checkout payments fail intermittently with HTTP 503 errors.
- Kubernetes events show Pod termination with reason `OOMKilled`.

##### Investigation
1. Fetch Pod status and exit code details:
   ```bash
   kubectl get pod payment-service-7f9b8c-x492 -n production -o jsonpath='{.status.containerStatuses[0].lastState.terminated}'
   ```
2. Inspect previous container logs prior to crash:
   ```bash
   kubectl logs payment-service-7f9b8c-x492 -n production --previous --tail=100
   ```

##### Commands Used
```bash
kubectl get pod payment-service-7f9b8c-x492 -n production
kubectl describe pod payment-service-7f9b8c-x492 -n production
kubectl logs payment-service-7f9b8c-x492 -n production --previous
```

##### Logs
```text
State:          Terminated
  Reason:       OOMKilled
  Exit Code:    137
  Started:      Wed, 29 Jul 2026 10:14:02 +0000
  Finished:     Wed, 29 Jul 2026 10:15:30 +0000
Log Output:
[JVM] Initializing Java heap memory (MaxHeapSize=2048M)...
[JVM] Terminated by Linux Kernel Out-Of-Memory Killer.
```

##### Diagnosis
Exit Code 137 confirms the Linux Kernel OOM Killer terminated the container because total RAM consumption exceeded the Cgroup limit (`memory.limit: 2Gi`).

##### Root Cause
The Java JVM was configured with `-Xmx2048m` (2GB Heap), matching the exact Kubernetes container limit (`2Gi`). The JVM allocated an additional 400MB for Off-Heap metaspace, thread stacks, and Garbage Collection tables, exceeding the 2GB Cgroup ceiling.

##### Solution
1. Update Deployment YAML manifest to set memory limit to `3Gi` and configure JVM container awareness:
   ```yaml
   resources:
     requests:
       memory: "1.5Gi"
     limits:
       memory: "3Gi"
   env:
     - name: JAVA_TOOL_OPTIONS
       value: "-XX:MaxRAMPercentage=75.0"
   ```
2. Apply updated Deployment:
   ```bash
   kubectl apply -f deployment.yaml -n production
   ```

##### Verification
Verify deployment rollout completes cleanly and restart count remains 0:
```bash
kubectl rollout status deployment/payment-service -n production
kubectl get pods -l app=payment-service -n production
```

##### Prevention
- Set `JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0"` on all Java containers to reserve 25% memory overhead for JVM off-heap allocations.
- Configure VPA (Vertical Pod Autoscaler) in `Recommendation` mode to audit container memory limits.

##### Interviewer's Follow-up Questions
- **Q**: What is the difference between CPU limits causing throttling vs Memory limits causing OOMKilled?
- **A**: CPU is a compressible resource; exceeding CPU limits causes kernel CFS throttling (slower response time). Memory is an in-compressible resource; exceeding memory limits forces immediate kernel process termination (`SIGKILL`).

---

### Domain 3: AWS Cloud Security Scenarios

#### Scenario 3.1: AWS Lambda Function Accessing RDS PostgreSQL Throws `Task timed out after 30.00 seconds`

##### Problem Statement
An AWS Lambda function processing order checkouts fails intermittently with CloudWatch log output: `Task timed out after 30.00 seconds`.

##### Symptoms
- API Gateway returns HTTP 504 Gateway Timeout.
- CloudWatch metrics show Lambda concurrency reaching 200 execution instances.

##### Investigation
1. Inspect CloudWatch Log Group `/aws/lambda/prod-checkout-function`:
   ```bash
   aws logs tail /aws/lambda/prod-checkout-function --follow
   ```
2. Inspect AWS X-Ray Tracing: Trace indicates 29.8 seconds were spent inside the PostgreSQL database connection initialization phase.

##### Commands Used
```bash
aws logs tail /aws/lambda/prod-checkout-function --since 15m
aws rds describe-db-instances --db-instance-identifier prod-postgres
aws ec2 describe-security-groups --group-ids sg-0123456789abcdef0
```

##### Logs
```text
2026-07-29T10:20:15.102Z START RequestId: e7a910f4-5d2e-4b1a-8c90-123456789abc
2026-07-29T10:20:15.105Z [INFO] Connecting to RDS PostgreSQL at prod-postgres.c123456.us-west-2.rds.amazonaws.com:5432...
2026-07-29T10:20:45.105Z END RequestId: e7a910f4-5d2e-4b1a-8c90-123456789abc
2026-07-29T10:20:45.105Z REPORT RequestId: e7a910f4-5d2e-4b1a-8c90-123456789abc Duration: 30000.00 ms Billed Duration: 30000 ms Memory Size: 512 MB Max Memory Used: 120 MB
2026-07-29T10:20:45.105Z [ERROR] Task timed out after 30.00 seconds
```

##### Diagnosis
The Lambda function is establishing a fresh TCP database connection on *every single invocation*. Under high concurrency (200 executions), Lambda instances exhausted the RDS PostgreSQL `max_connections` pool limit (100 connections), causing subsequent Lambda executions to hang waiting for an available DB socket until timing out at 30 seconds.

##### Root Cause
Missing connection pooling mechanism between ephemeral serverless Lambda invocations and the relational database.

##### Solution
1. Provision an **AWS RDS Proxy** between Lambda and the RDS PostgreSQL instance:
   ```bash
   aws rds create-db-proxy \
     --db-proxy-name prod-rds-proxy \
     --engine-family MYSQL \
     --auth "SecretArn=arn:aws:secretsmanager:us-west-2:123456789012:secret:prod/db-pass,AuthScheme=SECRETS_MANAGER" \
     --role-arn arn:aws:iam::123456789012:role/rds-proxy-role \
     --vpc-subnet-ids subnet-01234 subnet-05678
   ```
2. Update Lambda environment variable `DB_HOST` to point to the RDS Proxy Endpoint instead of the direct RDS Endpoint.

##### Verification
Verify Lambda execution duration drops from 30,000ms to < 45ms:
```bash
aws logs tail /aws/lambda/prod-checkout-function --since 5m
```

##### Prevention
- Never connect serverless functions directly to relational databases without RDS Proxy or specialized connection poolers (PgBouncer).
- Store DB credentials in AWS Secrets Manager with automated rotation.

##### Interviewer's Follow-up Questions
- **Q**: Why can't global variables outside the Lambda handler function fully solve database connection pooling?
- **A**: Global variables retain connections during Lambda container *warm starts*, but fail during *cold starts* when Lambda scales out to hundreds of new concurrent execution containers simultaneously.

---

## Architecture

### Senior Problem-Solving Decision Matrix

```text
+---------------------+-----------------------------------+-----------------------------------+
| Failure Symptom     | Primary Diagnostic Target         | Primary Remediation               |
+---------------------+-----------------------------------+-----------------------------------+
| HTTP 502 Bad Gateway| Ingress -> Service targetPort     | Match app listening port          |
| HTTP 504 Timeout    | App CPU / Database Query Locks    | Optimize query / Add RDS Proxy    |
| Exit Code 137       | Linux Cgroup Memory Limit         | Increase limit / Set JVM MaxRAM   |
| Exit Code 127       | Missing Binary / Entrypoint Path  | Fix Dockerfile PATH / Entrypoint  |
| State Lock Error    | DynamoDB LockID / Dead Process    | terraform force-unlock <ID>       |
| S3 403 AccessDenied | IAM Role / S3 Policy / KMS Policy | Check HTTPS & KMS Decrypt Actions |
+---------------------+-----------------------------------+-----------------------------------+
```

---

## Commands

### Top 20 Production Troubleshooting Commands Every Candidate Must Know

```bash
# 1. Inspect live process scheduling states and blocked I/O
vmstat 1 5

# 2. Inspect real-time disk I/O utilization and wait latency per device
iostat -xz 1 5

# 3. List socket connections, listening ports, and PIDs
ss -tulpn

# 4. Filter dmesg logs for kernel Out-Of-Memory events
dmesg -T | grep -i oom

# 5. Check inode utilization across mounted filesystems
df -i

# 6. Stream logs from previous crashed container in Kubernetes
kubectl logs <pod_name> -n <namespace> --previous --tail=200

# 7. Inspect detailed events and failure reasons for K8s objects
kubectl describe pod <pod_name> -n <namespace>

# 8. Check real-time CPU and Memory usage of Kubernetes pods
kubectl top pods -A --sort-by=memory

# 9. Force release stuck Terraform state lock
terraform force-unlock <lock_id>

# 10. Audit HCL code against remote state without modifying infrastructure
terraform plan

# 11. Trace system calls of a stuck running process
sudo strace -fp <PID> -e trace=open,read,write,connect

# 12. List open file descriptors held by a specific process
sudo lsof -p <PID>

# 13. Perform iterative DNS trace lookup
dig +trace api.example.com

# 14. Capture raw network packets on interface for port 443
sudo tcpdump -i eth0 -n port 443 -w capture.pcap

# 15. Real-time network route hop analysis with packet loss statistics
mtr --report api.example.com

# 16. Measure HTTP response timing breakdowns (DNS, TCP, TLS, TTFB)
curl -w "DNS: %{time_namelookup}s | Connect: %{time_connect}s | TLS: %{time_appconnect}s | TTFB: %{time_starttransfer}s | Total: %{time_total}s\n" -o /dev/null -s https://api.example.com

# 17. Verify AWS CLI authenticated identity and account ID
aws sts get-caller-identity

# 18. Connect to EC2 instance terminal securely without SSH key or open port 22
aws ssm start-session --target <instance_id>

# 19. Tail live CloudWatch log events
aws logs tail /aws/lambda/<function_name> --follow

# 20. Scan container image for critical security vulnerabilities
trivy image --severity CRITICAL <image_name>
```

---

## Configuration Examples

### Complete Production Post-Mortem Template (`post_mortem.md`)

```markdown
# Root Cause Analysis (RCA) - Production Outage Incident #48192

**Incident Date**: 2026-07-29  
**Severity**: P1 - Critical  
**Service Impacted**: Payment API Checkout Service  
**Downtime Duration**: 24 Minutes (10:14 UTC - 10:38 UTC)  
**Authors**: SRE On-Call Team  

## Executive Summary
Between 10:14 UTC and 10:38 UTC, the Payment API Service experienced an HTTP 503 error rate of 42%, impacting ~18,000 user checkout attempts. The incident was caused by memory exhaustion (`OOMKilled`) across all Payment API Kubernetes pods following an un-throttled JVM heap allocation spike.

## Timeline of Events (UTC)
- **10:14**: Automated PagerDuty alert fires: `HighHttp5xxErrorRate > 2%`.
- **10:16**: SRE On-Call engineer acknowledges incident; initiates incident bridge.
- **10:18**: Triage reveals 8 out of 10 `payment-service` pods trapped in `CrashLoopBackOff` with Exit Code 137.
- **10:22**: Temporary mitigation applied: Scaled deployment replicas to 25 nodes to handle traffic.
- **10:30**: Permanent fix deployed: Updated JVM `-XX:MaxRAMPercentage=75.0` and increased pod memory limits to `3Gi`.
- **10:38**: Pod restart count stabilized at 0; HTTP 5xx error rate dropped to 0.0%. Incident resolved.

## Root Cause
The payment service update deployed at 10:00 UTC removed the `JAVA_TOOL_OPTIONS` container awareness environment variable. Under peak memory allocation, the JVM attempted to allocate off-heap memory exceeding the 2GB container Cgroup limit, triggering the Linux kernel OOM Killer.

## Corrective Actions & Prevention Items
1. **[Immediate]** Enforce `-XX:MaxRAMPercentage=75.0` in base Java Dockerfile templates. (Owner: DevOps Team)
2. **[Preventative]** Add Kyverno policy-as-code validation requiring container memory requests and limits to be specified for all deployments. (Owner: Security Team)
3. **[Alerting]** Configure CloudWatch alarm for JVM Metaspace memory utilization > 85%. (Owner: SRE Team)
```

---

## Hands-on Labs

### Lab 12.1: Simulating and Resolving a Kubernetes `CrashLoopBackOff` Outage in a Live Cluster

#### Objective
Intentionally deploy a broken microservice manifest into a local Kubernetes cluster, diagnose the failure using `kubectl` inspection commands, identify the missing dependency, and apply a clean fix.

#### Prerequisites
- Minikube or Kind cluster running.
- `kubectl` CLI installed.

#### Estimated Time
- 15 Minutes

#### Steps

1. Create a workspace namespace:
   ```bash
   kubectl create namespace lab-troubleshoot
   ```

2. Deploy a broken application manifest that references a non-existent ConfigMap:
   ```bash
   cat << 'EOF' | kubectl apply -f -
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: broken-api
     namespace: lab-troubleshoot
   spec:
     replicas: 2
     selector:
       matchLabels:
         app: broken-api
     template:
       metadata:
         labels:
           app: broken-api
       spec:
         containers:
           - name: api
             image: alpine
             command: ["/bin/sh", "-c", "cat /etc/config/db_host && sleep 3600"]
             volumeMounts:
               - name: config-vol
                 mountPath: /etc/config
         volumes:
           - name: config-vol
             configMap:
               name: missing-db-config
   EOF
   ```

3. Observe the failure state:
   ```bash
   kubectl get pods -n lab-troubleshoot
   ```

4. Execute diagnostic commands:
   ```bash
   kubectl describe pod -l app=broken-api -n lab-troubleshoot
   ```
   Look for error in events: `configmap "missing-db-config" not found`.

5. Fix the outage by creating the missing ConfigMap:
   ```bash
   kubectl create configmap missing-db-config \
     --from-literal=db_host='postgres.production.svc.cluster.local' \
     -n lab-troubleshoot
   ```

#### Expected Output
```text
configmap/missing-db-config created
NAME                          READY   STATUS    RESTARTS   AGE
broken-api-7f9b8c5d-x492a     1/1     Running   0          10s
broken-api-7f9b8c5d-y821b     1/1     Running   0          10s
```

#### Verification
Stream logs to verify the container read the ConfigMap and is running:
```bash
kubectl logs -l app=broken-api -n lab-troubleshoot
```

#### Cleanup
```bash
kubectl delete namespace lab-troubleshoot
```

---

## Common Mistakes

Here are the top 5 interview mistakes made by junior DevOps candidates during scenario rounds:

1. **Jumping Straight to Solutions Without Investigating Logs**: Answering *"I will restart the Kubernetes cluster"* immediately when asked about an HTTP 502 error, without asking for error logs or status codes.
2. **Ignoring System Resource Metrics**: Focusing solely on application code bugs while neglecting host CPU load averages, disk inode saturation, or memory OOM events.
3. **Recommending Permanent High-Risk Commands**: Suggesting `chmod 777 -R /` or `kill -9 1` during a terminal troubleshooting scenario.
4. **Failing to Explain "Why" a Command is Used**: Running `strace -p 1042` without explaining to the interviewer that you are tracing open file system calls to isolate a stuck database socket.
5. **Forgetting Prevention & Root Cause Analysis**: Stopping the answer as soon as the service restarts, without explaining how to prevent the incident from recurring (monitoring, alerts, automated rollbacks).

---

## Best Practices

1. **Follow the 5-Step Diagnostic Hierarchy**: Always state your structured diagnostic path to the interviewer before executing commands.
2. **Quantify Operational Metrics**: Use precise technical language (e.g. *"Checking p99 latency percentiles via PromQL"*, *"Verifying TCP 3-Way Handshake SYN-ACK flags via tcpdump"*).
3. **Emphasize Zero-Downtime Operations**: Always favor non-disruptive fixes (e.g. `kubectl rollout restart`, `terraform plan`, graceful `kill -15`) over destructive restarts.
4. **Highlight Automation & Policy-as-Code**: Propose automated guardrails (Kyverno policies, Checkov security scans, Terraform lifecycle rules) to prevent human errors.
5. **Maintain Calm Under Pressure**: Approach complex interview outages with structured curiosity and methodical elimination of variables.

---

## Troubleshooting Guide

### Quick Triage Matrix for 10 Common Production Emergencies

#### 1. Linux Disk Full (`No space left on device`), but `df -h` shows 30% available space
- **Root Cause**: 100% Inode exhaustion (`df -i`).
- **Fix**: Find and delete directories containing millions of empty micro-files: `find /tmp -type f -empty -delete`.

#### 2. Deleted file still consuming disk space
- **Root Cause**: Running process holds an open File Descriptor (`fd`) to deleted file.
- **Fix**: Truncate file handle directly: `echo "" > /proc/<PID>/fd/<FD_NUM>`.

#### 3. Kubernetes Pod Trapped in `ImagePullBackOff`
- **Root Cause**: Invalid image tag, missing private registry secret (`imagePullSecrets`), or ECR auth token expired.
- **Fix**: Verify image tag spelling and refresh ECR authentication token secret.

#### 4. Terraform `Error acquiring state lock`
- **Root Cause**: Previous process crashed leaving stale DynamoDB lock entry.
- **Fix**: Release lock safely: `terraform force-unlock <LOCK_ID>`.

#### 5. AWS S3 `403 Access Denied` over HTTPS
- **Root Cause**: S3 Bucket policy, KMS key policy, or IAM role policy explicit DENY.
- **Fix**: Audit `aws:SecureTransport` conditions and grant KMS `kms:Decrypt` permission to IAM Role.

---

## Frequently Asked Questions

### Q1: How should I structure my answer when an interviewer presents a vague scenario like "Our website is down, what do you do?"
**Answer**: Follow the 5-Step Framework:
1. **Clarify Scope**: Ask what error codes users see (HTTP 500, 502, 504, connection timeout?) and what changed recently (new deployment?).
2. **Inspect Edge & Load Balancers**: Check DNS resolution, ALB health checks, and WAF rules.
3. **Inspect Application Tier**: Check Kubernetes Pod status (`kubectl get pods`), container logs (`kubectl logs --previous`), and resource metrics (`kubectl top`).
4. **Inspect Infrastructure & Database**: Check database CPU/memory, connection pool limits, and disk space.
5. **Apply Fix & Document RCA**: Apply minimal fix, verify health metrics clear, and document prevention items.

---

## Interview Questions

### Beginner Scenarios

#### Q1: Scenario: You receive a PagerDuty alert indicating an NGINX web server is returning HTTP 502 Bad Gateway. Walk me through your triage process.
- **Difficulty**: Beginner Scenario
- **Expected Answer**: HTTP 502 indicates NGINX (the reverse proxy) cannot establish a valid TCP connection to the upstream application backend.
- **Detailed Explanation**:
  1. Check NGINX error logs: `tail -n 50 /var/log/nginx/error.log`. Look for `connect() failed (111: Connection refused) while connecting to upstream`.
  2. Verify backend application process status: `systemctl status node-api` or `kubectl get pods`.
  3. Verify backend listening port using socket statistics: `ss -tulpn | grep 8080`.
  4. Root Cause: Backend process crashed or is listening on a different port than configured in NGINX `proxy_pass http://127.0.0.1:8080`.
  5. Fix: Restart backend service or update NGINX `proxy_pass` port configuration and reload NGINX: `nginx -s reload`.
- **Why Interviewer Asked This**: Core web architecture troubleshooting question.
- **Common Wrong Answer**: *"Restart NGINX immediately."* (Incorrect: The problem is in the backend, not NGINX).
- **Best Answer**: Differentiate proxy layer from upstream backend application layer systematically.
- **Follow-up Questions**:
  - What is the difference between HTTP 502 Bad Gateway and HTTP 504 Gateway Timeout?

---

### Intermediate Scenarios

#### Q2: Scenario: A developer ran `git push origin main --force` and accidentally overwrote 20 commits on the shared team main branch. How do you recover the lost commits on remote?
- **Difficulty**: Intermediate Scenario
- **Expected Answer**: Use `git reflog` on a team member's local machine who had pulled the original `main` branch recently, locate the pre-force-push commit SHA, and force-push the restored branch back to origin.
- **Detailed Explanation**:
  1. Have a developer run `git reflog` on their local machine.
  2. Locate the commit SHA corresponding to `main@{1}` prior to the force push (e.g. `e7a910f`).
  3. Re-create a temporary local branch pointing to that SHA:
     ```bash
     git checkout -b recovery-branch e7a910f
     ```
  4. Force-push the recovered history back to remote `main`:
     ```bash
     git push origin recovery-branch:main --force-with-lease
     ```
  5. Enable GitHub/GitLab **Branch Protection Rules** immediately to prohibit `force push` on `main`.
- **Why Interviewer Asked This**: Evaluates Git incident recovery and team workflow protection competence.
- **Common Wrong Answer**: *"Re-clone the repository from GitHub."* (Fails: Remote repository is already overwritten!).
- **Best Answer**: Explain local reflog inspection and `--force-with-lease` push recovery.
- **Follow-up Questions**:
  - How does `--force-with-lease` differ from raw `--force`?

---

### Advanced Scenarios

#### Q3: Scenario: An AWS EKS Kubernetes cluster worker node transitions to `NotReady` status. Pods on that node stop responding, and Cluster Autoscaler is failing to evict them. How do you resolve the node failure safely without causing data corruption?
- **Difficulty**: Advanced Scenario
- **Expected Answer**: Inspect Node conditions via `kubectl describe node`, check Kubelet daemon health via `journalctl`, safely drain workloads using `--ignore-daemonsets`, and recycle the EC2 instance via ASG node group replacement.
- **Detailed Explanation**:
  1. Inspect Node status:
     ```bash
     kubectl describe node node-prod-02
     ```
     Inspect `Conditions`: `Ready = False`, `Reason = KubeletStopped` or `MemoryPressure`.
  2. Attempt to drain non-daemonset pods gracefully:
     ```bash
     kubectl drain node-prod-02 --ignore-daemonsets --delete-emptydir-data --timeout=60s
     ```
  3. If Kubelet is completely unresponsive and node cannot be drained safely:
     Force terminate the EC2 instance via AWS CLI:
     ```bash
     aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
     ```
  4. Kubernetes Control Plane will detect node deletion, mark node as removed, and immediately reschedule pending pods onto healthy remaining nodes.
  5. AWS Auto Scaling Group (ASG) will launch a fresh EC2 replacement instance automatically.
- **Why Interviewer Asked This**: Senior Kubernetes node lifecycle and cloud infrastructure troubleshooting evaluation.
- **Common Wrong Answer**: *"Delete the Kubernetes namespace and recreate it."*
- **Best Answer**: Detail `kubectl describe node` -> `kubectl drain` -> EC2 instance termination -> ASG auto-healing.
- **Follow-up Questions**:
  - What is the default node monitoring grace period before Kubernetes marks an un-responsive node as `NotReady`? (Default 40 seconds).

---

## HR Perspective

### How Senior Engineering Managers Score Candidate Scenario Responses

```text
+-----------------------------------------------------------------------+
|                 SCENARIO INTERVIEW SCORECARD METRICS                  |
+-----------------------------------------------------------------------+
| 1. Problem-Solving Methodology (40%)                                  |
|    - Structured elimination of variables, 5-Step diagnostic hierarchy |
+-----------------------------------------------------------------------+
| 2. Deep Technical Competence (40%)                                    |
|    - Precise CLI commands, log interpretation, accurate root cause    |
+-----------------------------------------------------------------------+
| 3. Operational Rigor & Prevention (20%)                               |
|    - Zero-downtime execution, RCA post-mortem mindset, guardrails     |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

### Essential Troubleshooting Command Quick Reference

```text
+---------------------+-----------------------------------------------------------------+
| Outage Type         | Key Diagnostic Command                                          |
+---------------------+-----------------------------------------------------------------+
| Linux CPU Load      | vmstat 1 5 \| top -b -n 1 \| uptime                             |
| Disk I/O Bottleneck | iostat -xz 1 5 \| sudo iotop -oP                                |
| Inode Exhaustion    | df -i \| find /tmp -type f -empty -delete                      |
| Deleted File Locks  | sudo lsof \| grep deleted                                       |
| Network Sockets     | ss -tulpn \| netstat -s                                         |
| K8s CrashLoop       | kubectl logs <pod> --previous \| kubectl describe pod <pod>     |
| K8s Node NotReady   | kubectl describe node <node> \| journalctl -u kubelet -n 100    |
| Terraform Lock      | terraform force-unlock <LOCK_ID>                                |
| AWS IAM Access      | aws sts get-caller-identity \| aws cloudtrail lookup-events     |
| Network Latency     | mtr --report api.example.com \| curl -w "@curl-format.txt"      |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Production Incident | Immediate Triage Command | Root Cause | Long-Term Prevention |
| :--- | :--- | :--- | :--- |
| **High CPU Wait (`wa`)** | `iostat -xz 1` | Slow disk I/O / Exhausted EBS IOPS | Upgrade EBS volume to `gp3` with provisioned IOPS |
| **K8s Exit Code 137** | `kubectl describe pod` | Memory Cgroup limit exceeded (OOM) | Set container memory limit higher & configure JVM MaxRAM |
| **Git Force Push Overwrite**| `git reflog` | Branch overwritten on remote origin | Enforce GitHub Branch Protection Rules on `main` |
| **AWS S3 Access Denied** | `aws sts get-caller-identity` | Missing KMS Decrypt or S3 Bucket Policy DENY | Add HTTPS condition and grant KMS key permissions |
| **TF State Locked** | `terraform force-unlock <ID>` | Crashed CI build left stale DynamoDB lock | Set CI job timeouts & automate unlock cleanup |

---

## Summary

This masterclass has provided complete coverage of production incident troubleshooting, systemic root cause analysis (RCA), and scenario-based technical interview mastery across Linux OS, Computer Networking, Version Control, Docker Containers, Kubernetes Orchestration, Terraform IaC, AWS Cloud, CI/CD Delivery Pipelines, Prometheus Observability, and DevSecOps Security Breaches.

Proceed next to review the **Bonus Career Modules** (Resume Templates, Cover Letters, LinkedIn Optimization, AI Mock Interview Prompts, Flashcards, and 30-Day Study Schedule) to finalize your interview preparation portfolio.

---

## Additional Resources

- **Google Site Reliability Engineering (SRE) Incident Response Guide**: [sre.google/sre-book/incident-response](https://sre.google/sre-book/incident-response)
- **AWS Incident Response Guide**: [docs.aws.amazon.com/whitepapers/latest/aws-incident-response-guide](https://docs.aws.amazon.com/whitepapers/latest/aws-incident-response-guide)
- **Kubernetes Troubleshooting Guide**: [kubernetes.io/docs/tasks/debug](https://kubernetes.io/docs/tasks/debug)

---

*(End of 12-Scenario-Based-Interview.md)*
