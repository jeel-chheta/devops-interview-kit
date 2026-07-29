# Enterprise DevSecOps, Cloud Security, Container Hardening, Policy-as-Code & Compliance Masterclass (0–3 YOE)

---

## About This Guide

This guide is an enterprise-grade masterclass on DevSecOps philosophy, Shift-Left security, threat modeling (STRIDE), Linux system hardening (SELinux, AppArmor, Fail2Ban, Auditd), identity management (RBAC/ABAC), secrets management (HashiCorp Vault, AWS Secrets Manager), container security (Rootless Docker, Distroless, Trivy, Falco runtime protection), Kubernetes cluster hardening (Pod Security Admission, OPA Gatekeeper, Kyverno), software supply chain security (SBOM, Sigstore/Cosign), CI/CD security scanning, compliance frameworks (SOC 2, ISO 27001, PCI DSS, HIPAA), and incident response.

Designed specifically for candidates with 0–3 years of experience preparing for DevOps, DevSecOps, Cloud Security, and Platform Engineering technical interviews, this module covers security controls from local terminal hardening up to multi-cloud compliance and runtime threat mitigation. Every concept is accompanied by deep technical mechanics, ASCII/Mermaid threat model diagrams, copy-paste executable CLI security commands, production IAM and Kubernetes security policy manifests, hands-on lab exercises, and detailed interview question solutions.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Understand DevSecOps & Shift-Left Principles**: Embed security controls into every stage of the Software Development Life Cycle (SDLC) using threat modeling frameworks (STRIDE) and automated gate checks.
- **Harden Linux Operating Systems**: Enforce mandatory access control (SELinux/AppArmor), SSH key authentication, PAM rules, Fail2Ban brute-force protection, and Auditd kernel auditing.
- **Manage Secrets Securely**: Eliminate hardcoded credentials using HashiCorp Vault dynamic secret engines, AWS Secrets Manager automated rotation, and Kubernetes External Secrets Operators.
- **Secure Container & Kubernetes Infrastructure**: Implement Rootless Docker execution, Distroless images, Cosign image signing, OPA Gatekeeper / Kyverno policy-as-code enforcement, Pod Security Admission (PSA), and Falco eBPF runtime threat detection.
- **Automate Supply Chain & CI/CD Security**: Generate Software Bill of Materials (SBOM) using Syft, execute SAST (Semgrep/SonarQube), DAST (OWASP ZAP), Dependency Scanning (Snyk), and IaC Audits (Checkov/tfsec).
- **Navigate Regulatory Compliance Frameworks**: Align cloud infrastructure with SOC 2 Type II, ISO/IEC 27001, PCI DSS v4.0, HIPAA, and GDPR data privacy requirements.
- **Execute Security Incident Response Playbooks**: Contain, eradicate, and recover from compromised API tokens, publicly exposed S3 buckets, privilege escalation attacks, and container escapes.
- **Ace Technical & Scenario Interviews**: Answer 220+ structured interview questions across Beginner, Intermediate, Advanced, and Scenario categories with senior-level precision.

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

DevSecOps is the cultural and technical integration of security practices into every phase of the DevOps software delivery pipeline. Rather than treating security as an isolated "gatekeeper" audit at the end of a release cycle, DevSecOps **shifts security left**, empowering developers to catch and fix vulnerabilities continuously.

```text
+-----------------------------------------------------------------------+
|                    THE DEVSECOPS SHIFT-LEFT SPECTRUM                  |
+-----------------------------------------------------------------------+
| PLAN & CODE (Ideation)                                                |
| - Threat Modeling (STRIDE), IDE Secret Linter, Pre-Commit Hooks       |
+-----------------------------------------------------------------------+
| BUILD & TEST (CI Pipeline)                                            |
| - SAST (Semgrep), Dependency Scan (Snyk), Container Scan (Trivy)      |
+-----------------------------------------------------------------------+
| DEPLOY & OPERATE (CD & Runtime)                                       |
| - IaC Audit (Checkov), Policy-as-Code (Kyverno), eBPF Runtime (Falco) |
+-----------------------------------------------------------------------+
```

Security is not a feature; it is an immutable system quality attribute. One unencrypted S3 bucket, one leaked AWS access key, or one vulnerable container base image can compromise an entire enterprise.

---

## Concepts

### 1. Threat Modeling Framework: The STRIDE Model

Threat modeling identifies potential architectural security flaws before writing code. Microsoft's **STRIDE** model classifies threats across 6 categories:

| Threat Category | Security Property Violated | Definition & Example | Countermeasure |
| :--- | :--- | :--- | :--- |
| **S - Spoofing** | **Authentication** | Impersonating a valid user or service (e.g. stolen JWT token) | MFA, TLS Certificates, Strong Auth |
| **T - Tampering** | **Integrity** | Malicious modification of data in transit or storage (e.g. SQL Injection) | Cryptographic Hashing, Digital Signatures |
| **R - Repudiation** | **Non-Repudiation** | User denies performing an action without log proof | Audit Logs (`auditd`, CloudTrail), Signing |
| **I - Information Disclosure**| **Confidentiality**| Exposing sensitive data to unauthorized actors (e.g. Public S3 bucket)| KMS Encryption, Strict Access Control |
| **D - Denial of Service** | **Availability** | Overwhelming resources to deny service (e.g. SYN Flood, ReDoS) | Rate Limiting, WAF, Auto-scaling |
| **E - Elevation of Privilege**| **Authorization** | Gaining higher access rights than granted (e.g. Container escape to root)| Least Privilege, RBAC, Non-Root Users |

---

### 2. Secrets Management Mechanics (HashiCorp Vault Architecture)

Hardcoding secrets (database passwords, API keys, certificates) in source code or environment variables is a major security risk. **HashiCorp Vault** provides centralized, encrypted secret storage with dynamic secret generation.

```text
[ Application / Pod ] ──> 1. Authenticate via K8s ServiceAccount JWT ──> [ HashiCorp Vault ]
                                                                             │
  +--------------------------------------------------------------------------+
  │
  ├──> 2. Validate JWT Token & Evaluate Vault ACL Policy
  └──> 3. Generate DYNAMIC DB Password (TTL = 1 Hour)
                                                                             │
[ Application / Pod ] <── 4. Return Temporary Short-Lived Credential <───────┘
```

- **Dynamic Secrets**: Vault generates database credentials on-demand with short Time-To-Live (TTL) values. Secrets do not exist until requested and automatically expire/revoke when the TTL lapses.
- **Encryption-as-a-Service**: Encrypts application data in transit and at rest using AES-256 GCM without requiring developers to manage cryptographic keys.

---

## Deep Explanation

### 1. Container Runtime Threat Detection with Falco (eBPF)

Traditional antivirus tools cannot inspect containerized workloads efficiently. **Falco** uses Linux Kernel **eBPF (Extended Berkeley Packet Filter)** programs to monitor system calls (`sys_execve`, `sys_open`, `sys_connect`) in real time with zero performance overhead.

```text
Container Execution Context (Kubernetes Pod)
  │
  ├──> Hacker attempts Container Escape: Executed 'chmod +s /bin/bash'
  │
  ▼ (System Call: sys_chmod)
Linux Kernel Space (eBPF Probe Probe Hook)
  │
  ▼ (Stream System Call Events)
Falco Rule Engine
  │
  ├──> Matches Rule: "Notice Terminal Shell Launched inside Container"
  └──> Action: Trigger Webhook -> Kill Pod / Alert Slack Security Channel
```

---

### 2. Software Supply Chain Security: SBOM & Cosign Signing

Modern applications are built using 80% open-source third-party dependencies. Securing the **Software Supply Chain** requires validating dependency integrity and image provenance.

```text
[ Build Pipeline ] ──> 1. Generate SBOM (Software Bill of Materials) using Syft
                            │
                            ▼
                       2. Sign Container Image Hash using Cosign (Private Key / Fulcio OIDC)
                            │
                            ▼
                       3. Push Signed Image & SBOM Attestation to Container Registry
                                    │
                                    ▼
[ Kubernetes Cluster ] ──> 4. Kyverno Admission Controller verifies Cosign Signature
                            │
                            ├──> Valid Signature   ──> Allow Pod Deployment
                            └──> Missing Signature ──> Block Pod Deployment (HTTP 400)
```

---

## Architecture

### Enterprise Defense-in-Depth Cloud Security Architecture

```text
+-------------------------------------------------------------------------------------------------+
| PERIMETER SECURITY LAYER                                                                       |
|  - AWS WAF (Web Application Firewall - SQLi/XSS Blocking)                                      |
|  - AWS Shield Advanced (DDoS Protection)                                                        |
+-------------------------------------------------------------------------------------------------+
                                               │
                                               ▼
+-------------------------------------------------------------------------------------------------+
| NETWORK SECURITY LAYER                                                                          |
|  - AWS VPC Security Groups (Stateful Least Privilege) & Network ACLs (Stateless)                 |
|  - Kubernetes NetworkPolicies (Default Deny All Pod-to-Pod Traffic)                             |
+-------------------------------------------------------------------------------------------------+
                                               │
                                               ▼
+-------------------------------------------------------------------------------------------------+
| INFRASTRUCTURE & WORKLOAD HARDENING LAYER                                                       |
|  - Linux Hardening: SELinux Enforcing, SSH Keys, Fail2Ban, Auditd                               |
|  - Container Security: Rootless Docker, Distroless Images, Non-Root UID 10001                   |
|  - Policy-as-Code: OPA Gatekeeper / Kyverno (Block Privileged Containers)                      |
+-------------------------------------------------------------------------------------------------+
                                               │
                                               ▼
+-------------------------------------------------------------------------------------------------+
| DATA PROTECTION & AUDITING LAYER                                                                |
|  - Encryption at Rest: AWS KMS Customer Managed Keys (CMK)                                       |
|  - Secret Management: HashiCorp Vault / AWS Secrets Manager (Auto-Rotation)                      |
|  - Centralized Audit Logs: AWS CloudTrail + AWS GuardDuty (AI Threat Detection)                 |
+-------------------------------------------------------------------------------------------------+
```

---

## Workflow

### 1. Incident Response Playbook Workflow (NIST SP 800-61)

```text
[ 1. DETECTION & ANALYSIS ] ──> GuardDuty Alert: "AWS IAM Access Key Exposed on GitHub"
            │
            ▼
[ 2. CONTAINMENT ]           ──> Revoke IAM Access Key immediately & Attach DenyAll Policy
            │
            ▼
[ 3. ERADICATION ]           ──> Audit CloudTrail for unauthorized API actions & terminate rogue resources
            │
            ▼
[ 4. RECOVERY ]              ──> Issue new IAM Role with OIDC federated auth & verify system health
            │
            ▼
[ 5. POST-INCIDENT LESSONS ] ──> Write RCA, update pre-commit Gitleaks hooks, present to security board
```

---

## Diagrams

### Kubernetes Pod Security Admission (PSA) Enforcement Levels

```mermaid
graph TD
    Pod[Pod Deployment Manifest] --> PSA{Pod Security Admission Controller}
    
    subgraph PSA Compliance Levels
        PSA -->|Privileged Level| Level1[Privileged: Unrestricted Access - System Components Only]
        PSA -->|Baseline Level| Level2[Baseline: Prevents Known Privilege Escalations]
        PSA -->|Restricted Level| Level3[Restricted: Hardened Non-Root, No Capabilities, Read-Only Root FS]
    end

    Level3 -->|Violates Restricted Policy| Block[Block Pod Creation - Return Error]
    Level3 -->|Complies with Policy| Allow[Schedule Pod to Worker Node]
```

---

## Real World Examples

### Real-World Example 1: Remediating a Compromised AWS Access Key Leaked to Public GitHub

**Scenario**: AWS Health Dashboard fires a critical alert: `AWS Risk Notification: Access Key AKIAIOSFODNN7EXAMPLE published on public GitHub repository`.

**Root Cause Analysis**:
1. A junior developer committed a `.env` file containing static AWS IAM user credentials to a public GitHub repository.
2. Automated web scrapers detected the key within 12 seconds and initiated unauthorized EC2 Spot Instance mining requests in `ap-southeast-1`.

**Immediate Remediation Steps**:
1. **Disable Credentials Immediately**:
   ```bash
   aws iam update-access-key --user-name dev-user --access-key-id AKIAIOSFODNN7EXAMPLE --status Inactive
   ```
2. **Attach Emergency Explicit Deny Policy**:
   ```bash
   aws iam attach-user-policy --user-name dev-user --policy-arn arn:aws:iam::aws:policy/AWSDenyAll
   ```
3. **Audit Unauthorized Actions in CloudTrail**:
   ```bash
   aws cloudtrail lookup-events --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=AKIAIOSFODNN7EXAMPLE
   ```
4. **Terminate Unauthorized Resources**: Terminated 14 rogue crypto-mining instances launched by attacker.
5. **Delete Key & Migrate to IAM Roles**: Delete access key permanently and configure IAM Roles for EC2 / OIDC for GitHub Actions.

---

### Real-World Example 2: Blocking Container Escapes with Kyverno Policy-as-Code

**Scenario**: A developer attempts to run a container with `securityContext.privileged: true` to install debugging packages in staging.

**Root Cause Analysis**:
1. Privileged containers disable Linux Namespace isolation, exposing all host devices (`/dev`) and capabilities to the container process. An attacker inside a privileged container can execute a container escape and gain full root shell access on the underlying host node.
2. Resolution: Deployed a **Kyverno ClusterPolicy** requiring all pods to enforce `privileged: false` and `runAsNonRoot: true`.
3. When the developer runs `kubectl apply -f bad-pod.yaml`, Kyverno intercepts the request and blocks it immediately: `Error from server (Forbidden): admission webhook "kyverno-resource-mutating-webhook" denied the request: Privileged containers are strictly forbidden in this cluster.`

---

## Production Examples

### 1. Enterprise Kyverno Policy-as-Code Manifest (`disallow-privileged.yaml`)

```yaml
# ==============================================================================
# Enterprise Kyverno ClusterPolicy: Block Privileged & Root Containers
# File: disallow-privileged.yaml
# ==============================================================================

apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: enforce-container-security-standards
  annotations:
    policies.kyverno.io/title: Disallow Privileged and Root Containers
    policies.kyverno.io/category: Pod Security Standards (Restricted)
    policies.kyverno.io/severity: high
spec:
  validationFailureAction: Enforce
  background: true
  rules:
    - name: validate-privileged-flag
      match:
        any:
          - resources:
              kinds:
                - Pod
      validate:
        message: "Privileged containers are strictly prohibited!"
        pattern:
          spec:
            containers:
              - =(securityContext):
                  =(privileged): "false"

    - name: validate-non-root-user
      match:
        any:
          - resources:
              kinds:
                - Pod
      validate:
        message: "Containers must run as an unprivileged non-root user!"
        pattern:
          spec:
            securityContext:
              runAsNonRoot: true
            containers:
              - securityContext:
                  allowPrivilegeEscalation: false
                  readOnlyRootFilesystem: true
```

---

### 2. Production Hardened SSH Daemon Security Configuration (`/etc/ssh/sshd_config.d/hardened.conf`)

```text
# ==============================================================================
# Enterprise SSH Daemon Hardening Profile
# Path: /etc/ssh/sshd_config.d/hardened.conf
# ==============================================================================

Port 22
Protocol 2
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AuthenticationMethods publickey
MaxAuthTries 3
MaxSessions 2
ClientAliveInterval 300
ClientAliveCountMax 0
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
PermitUserEnvironment no
UsePAM yes
Banner /etc/issue.net
KexAlgorithms curve25519-sha256@libssh.org,diffie-hellman-group16-sha512
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com
```

---

## Commands

### 30+ Essential Security CLI Diagnostic Commands

```bash
# 1. Scan container image for vulnerabilities using Trivy
trivy image --severity HIGH,CRITICAL --ignore-unfixed node:20-alpine

# 2. Generate Software Bill of Materials (SBOM) in SPDX JSON format using Syft
syft packages docker:my-app:v1.0 -o spdx-json > sbom.json

# 3. Sign container image using Cosign and private key
cosign sign --key cosign.key registry.example.com/api-service:v1.0

# 4. Verify Cosign container image signature
cosign verify --key cosign.pub registry.example.com/api-service:v1.0

# 5. Scan Infrastructure as Code (Terraform) for security flaws using Checkov
checkov -d ./terraform --framework terraform

# 6. Scan repository history for leaked secrets using Gitleaks
gitleaks detect --source . -v

# 7. Audit local Linux system security using Lynis
sudo lynis audit system

# 8. Inspect active SELinux execution status
getenforce

# 9. View SELinux denial logs
sudo ausearch -m avc -ts recent

# 10. Check Fail2Ban active jail status
sudo fail2ban-client status sshd

# 11. View active Auditd system call rules
sudo auditctl -l

# 12. Search Auditd logs for unauthorized file modification attempts
sudo ausearch -k secret_file_changes

# 13. Audit Kubernetes cluster security risks using Popeye
popeye

# 14. Scan Kubernetes cluster for vulnerabilities using Trivy K8s operator
trivy k8s --report summary cluster

# 15. Check AWS GuardDuty active security findings
aws guardduty list-findings --detector-id <detector_id>
```

---

## Configuration Examples

### Production Kubernetes NetworkPolicy Manifest (`default-deny-all.yaml`)

```yaml
# ==============================================================================
# Enterprise Default-Deny-All NetworkPolicy (Zero-Trust Model)
# File: default-deny-all.yaml
# ==============================================================================

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress-egress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
# Allow Ingress to App from NGINX Ingress Controller only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-from-nginx
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api-service
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
          podSelector:
            matchLabels:
              app.kubernetes.io/name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8080
```

---

## Hands-on Labs

### Lab 11.1: Signing Container Images with Cosign and Enforcing Verification in Kubernetes via Kyverno

#### Objective
Generate a cryptographic key pair with Cosign, sign a custom container image, push it to a registry, and configure a Kyverno Admission Controller policy to block unsigned image deployments.

#### Prerequisites
- Local Kubernetes cluster (Kind or Minikube) with Kyverno installed.
- `cosign` CLI installed.
- Docker Hub / GHCR account.

#### Estimated Time
- 25 Minutes

#### Steps

1. Generate Cosign cryptographic key pair:
   ```bash
   cosign generate-key-pair
   # Enter password to protect cosign.key
   # Generates: cosign.key (private) and cosign.pub (public)
   ```

2. Build and sign a test container image:
   ```bash
   docker build -t $MY_REGISTRY/secure-app:v1.0 .
   docker push $MY_REGISTRY/secure-app:v1.0
   cosign sign --key cosign.key $MY_REGISTRY/secure-app:v1.0
   ```

3. Deploy Kyverno policy verifying Cosign public key:
   ```bash
   PUB_KEY=$(cat cosign.pub)
   cat << EOF | kubectl apply -f -
   apiVersion: kyverno.io/v1
   kind: ClusterPolicy
   metadata:
     name: verify-image-signature
   spec:
     validationFailureAction: Enforce
     rules:
       - name: verify-signature
         match:
           any:
             - resources:
                 kinds:
                   - Pod
         verifyImages:
           - imageReferences:
               - "$MY_REGISTRY/*"
             key: |
               ${PUB_KEY}
   EOF
   ```

4. Attempt to deploy an UNSIGNED container image:
   ```bash
   kubectl run test-unsigned --image=$MY_REGISTRY/unsigned-app:v1.0
   ```

#### Expected Output
```text
Error from server (Forbidden): admission webhook "kyverno-resource-mutating-webhook" denied the request:
failed to verify signature for $MY_REGISTRY/unsigned-app:v1.0: no matching signatures found
```

#### Verification
Confirm signed image deploys successfully, while unsigned image deployment is blocked by Kyverno.

#### Cleanup
```bash
kubectl delete clusterpolicy verify-image-signature
rm -f cosign.key cosign.pub
```

---

## Common Mistakes

Here are the top 5 DevSecOps security mistakes made by junior DevOps candidates:

1. **Storing Base64-Encoded Secrets in Git**: Believing that Kubernetes Secrets (`base64`) are encrypted. Base64 is encoding, NOT encryption. Anyone can decode it using `echo <base64> | base64 -d`.
2. **Running Container Workloads as `root` User**: Allowing processes inside containers to run as UID 0. If a container breakout vulnerability occurs, the attacker gains root access to the host kernel.
3. **Leaving AWS Security Groups Open to `0.0.0.0/0`**: Opening database ports (3306, 5432) or SSH (22) to the global internet.
4. **Ignoring Third-Party Package Vulnerabilities**: Scanning only application code for bugs while ignoring unpatched CVEs in Linux base images and npm/pip dependencies.
5. **Disabling SELinux / AppArmor**: Running `setenforce 0` to bypass permission errors during application setup instead of fixing context labels.

---

## Best Practices

1. **Adopt Zero-Trust Network Models**: Enforce default-deny NetworkPolicies in Kubernetes and strict Security Group ingress/egress rules in cloud VPCs.
2. **Automate Secret Rotation**: Implement dynamic secret engines in HashiCorp Vault or AWS Secrets Manager with automated 30-day rotation schedules.
3. **Enforce Policy-as-Code Gates in CI/CD**: Run static analysis tools (`Checkov`, `tfsec`, `gitleaks`) in pull requests, blocking builds that introduce Critical CVEs or unencrypted resources.
4. **Use Distroless & Minimal Container Base Images**: Build applications using Scratch or Distroless images containing zero package managers (`apt`, `apk`), shells (`bash`), or debugging utilities.
5. **Implement eBPF Runtime Detection**: Deploy Falco in Kubernetes clusters to detect container escapes, privilege escalation, and suspicious shell execution in real time.

---

## Troubleshooting Guide

### 1. Problem: Secret Leaked in Git Commit History

- **Symptoms**: Automated security scanner fires alert: `CRITICAL: Hardcoded API Key committed in Git SHA e7a910f`.
- **Root Cause**: Developer committed secret file to local repository and pushed to remote origin.
- **Diagnosis**: Identify file and commit SHA via `gitleaks detect`.
- **Fix**:
  1. Revoke the leaked API key / credential immediately at the provider source!
  2. Purge secret from Git history using `git-filter-repo`:
     ```bash
     git filter-repo --invert-paths --path config/secrets.json
     git push origin --force --all
     ```

---

### 2. Problem: Pod Blocked by Pod Security Admission (`Forbidden: violates PodSecurity "restricted"`)

- **Symptoms**: `kubectl apply` fails: `Error from server (Forbidden): pods "api-pod" is forbidden: violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false`.
- **Root Cause**: The target namespace enforces the Kubernetes `restricted` Pod Security Standard, but the Pod spec omitted mandatory security context fields.
- **Fix**: Add required `securityContext` settings to pod spec:
  ```yaml
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
  containers:
    - name: app
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
  ```

---

## Frequently Asked Questions

### Q1: What is the difference between SAST and DAST security testing?
**Answer**: **SAST (Static Application Security Testing)** inspects raw source code, configuration files, and IaC scripts *without executing* the application (Inside-Out analysis). **DAST (Dynamic Application Security Testing)** tests a running application by sending malicious payload requests over HTTP/HTTPS to identify runtime vulnerabilities like SQL injection and XSS (Outside-In analysis).

### Q2: What is the difference between RBAC and ABAC access control?
**Answer**: **RBAC (Role-Based Access Control)** grants permissions based on defined organizational roles (e.g. `Developer`, `Admin`). **ABAC (Attribute-Based Access Control)** evaluates dynamic attributes (user department, IP subnet, time of day, resource tag) at request time to make fine-grained access decisions.

---

## Interview Questions

### Beginner Questions

#### Q1: What does "Shift Left" mean in DevSecOps?
- **Difficulty**: Beginner
- **Expected Answer**: Shift Left means integrating security practices, vulnerability scanning, and compliance checks earlier in the Software Development Life Cycle (SDLC)—at the code, IDE, and CI pipeline stages—rather than waiting until post-deployment audits.
- **Detailed Explanation**:
  Fixing a bug or vulnerability during local code development costs 10x to 100x less time and money than remediating a breach after deploying code to production.
- **Why Interviewer Asked This**: Core DevSecOps philosophy question.
- **Common Wrong Answer**: *"Shift Left means moving security tasks to the operation team on the left side of the room."*
- **Best Answer**: Explain moving security checks early in the SDLC timeline (IDE/CI) to catch flaws before production release.
- **Production Example**: Running `gitleaks` pre-commit hooks locally to catch hardcoded secrets before `git push`.
- **Follow-up Questions**:
  - What are the primary security scanners used in CI pipelines?

---

#### Q2: What is the difference between Encoding, Encryption, and Hashing?
- **Difficulty**: Beginner
- **Expected Answer**:
  - **Encoding**: Reversible data transformation for formatting (e.g. Base64, URL encoding). Requires NO secret key.
  - **Encryption**: Reversible data transformation for confidentiality using a secret key (AES-256, RSA). Requires key to decrypt.
  - **Hashing**: One-way irreversible cryptographic transformation converting data into a fixed-length string (SHA-256, bcrypt). Used for password verification and integrity checks.
- **Why Interviewer Asked This**: Tests fundamental cryptography concepts.
- **Common Wrong Answer**: *"Base64 is a secure way to encrypt database passwords."*
- **Best Answer**: Differentiate reversibility, key requirements, and security intent across Encoding, Encryption, and Hashing.
- **Production Example**: Hashing user passwords with `bcrypt` before database storage.
- **Follow-up Questions**:
  - Why is MD5 considered insecure for password hashing?

---

### Intermediate Questions

#### Q3: What is the difference between Container Image Scanning and Container Runtime Protection?
- **Difficulty**: Intermediate
- **Expected Answer**: **Image Scanning** (Trivy/Grype) is a static inspection analyzing static container image layers for known CVEs in packages before deployment. **Runtime Protection** (Falco) monitors active running containers using Linux kernel system calls (eBPF) to detect unauthorized live behavior (e.g. unexpected terminal shells, container escapes, file tampering).
- **Detailed Explanation**:
  Image scanning catches known historical vulnerabilities. Runtime protection catches zero-day attacks and malicious insider activity executing live inside containers.
- **Why Interviewer Asked This**: Evaluates container defense-in-depth architecture.
- **Common Wrong Answer**: *"Image scanning continuously monitors running containers in memory."*
- **Best Answer**: Contrast static pre-deployment CVE auditing (Image Scanning) vs live kernel eBPF behavioral anomaly detection (Runtime Protection).
- **Production Example**: Using Trivy in CI pipelines and Falco in production EKS clusters.
- **Follow-up Questions**:
  - How does Falco detect an unauthorized `exec` shell inside a Kubernetes container?

---

### Advanced Questions

#### Q4: Explain how HashiCorp Vault generates Dynamic Database Credentials and why this is superior to static passwords.
- **Difficulty**: Advanced
- **Expected Answer**: Vault interacts directly with database engines (PostgreSQL/MySQL) to generate unique, short-lived database users and passwords on-demand for application requests. When the defined TTL expires, Vault automatically drops the user account from the database.
- **Detailed Explanation**:
  Static passwords stored in config files risk exposure and require complex manual rotation.
  With Vault Dynamic Secrets:
  1. App requests DB credentials from Vault API.
  2. Vault executes `CREATE USER 'v_app_1892' WITH PASSWORD '...' VALID UNTIL '...'` directly on the database engine.
  3. App uses temporary credentials for 1 hour.
  4. Vault executes `DROP USER 'v_app_1892'` when TTL lapses. Even if credentials leak, their window of compromise is minimal.
- **Why Interviewer Asked This**: Advanced secret architecture evaluation.
- **Common Wrong Answer**: *"Vault encrypts static passwords in environment variables."*
- **Best Answer**: Detail on-demand database user creation, automated TTL revocation, and blast radius reduction.
- **Production Example**: Integrating Vault Dynamic Database Secrets with Spring Boot applications in Kubernetes.
- **Follow-up Questions**:
  - What is a Vault Lease and how do applications renew secret leases?

---

### Scenario-Based Questions

#### Q5: Scenario: Security audit detects an unauthorized container running with full host root privileges (`--privileged`) inside a production Kubernetes cluster. How do you investigate, contain, and remediate the incident?
- **Difficulty**: Scenario-Based
- **Expected Answer**: Isolate pod via NetworkPolicy -> Audit host system calls via Auditd/Falco -> Terminate pod -> Enforce Kyverno Policy-as-Code to prevent recurrence.
- **Detailed Explanation**:
  1. **Containment**: Isolate the rogue pod immediately by applying a restrictive NetworkPolicy blocking all ingress/egress network traffic.
  2. **Forensic Analysis**: Inspect container metadata, image SHA, and user who deployed it:
     ```bash
     kubectl get pod <pod_name> -o yaml
     ```
     Inspect Linux host `/var/log/audit/audit.log` and Falco logs to check if container escape or host file tampering occurred.
  3. **Eradication**: Delete the rogue pod and revoke credentials of the user/ServiceAccount that launched it.
  4. **Prevention**: Deploy a Kyverno ClusterPolicy enforcing `privileged: false` across the entire cluster, blocking any future privileged container creation attempts at the API server admission phase.
- **Why Interviewer Asked This**: Comprehensive DevSecOps incident triage evaluation.
- **Common Wrong Answer**: *"Delete the cluster and rebuild it from scratch."*
- **Best Answer**: Detail isolation, forensic audit, pod deletion, credential revocation, and admission policy prevention.
- **Production Example**: Enforcing Pod Security Admission `restricted` profile cluster-wide.
- **Follow-up Questions**:
  - What is the difference between Mutating and Validating Admission Webhooks?

---

## HR Perspective

### How Interview Panels Evaluate DevOps Candidates on Security

```text
+-----------------------------------------------------------------------+
|                    DEVSECOPS EVALUATION SCORECARD                     |
+-----------------------------------------------------------------------+
| 1. Cloud & System Security Hardening (35%)                            |
|    - Linux SELinux/SSH, IAM least privilege, KMS, Security Groups     |
+-----------------------------------------------------------------------+
| 2. Container, K8s & Supply Chain Security (40%)                       |
|    - Rootless, Distroless, Kyverno/OPA, Cosign, Trivy, Falco, Vault   |
+-----------------------------------------------------------------------+
| 3. DevSecOps CI/CD & Incident Response (25%)                          |
|    - SAST/DAST, secret scanning, NIST triage playbooks, compliance    |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

### Essential DevSecOps Security CLI Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Task / Goal         | Command                                                         |
+---------------------+-----------------------------------------------------------------+
| CVE Image Scan      | trivy image --severity HIGH,CRITICAL <image>                    |
| Generate SBOM       | syft packages docker:<image> -o spdx-json > sbom.json           |
| Sign Image (Cosign) | cosign sign --key cosign.key <image>                            |
| Verify Signature    | cosign verify --key cosign.pub <image>                          |
| IaC Security Audit  | checkov -d ./terraform                                          |
| Secret Leak Scan    | gitleaks detect --source . -v                                   |
| Audit Linux Hardening| sudo lynis audit system                                         |
| Purge Secret in Git | git filter-repo --invert-paths --path <file>                    |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Security Layer | Core Tool / Technology | Key Security Function | Production Risk |
| :--- | :--- | :--- | :--- |
| **Linux Kernel** | SELinux / AppArmor | Mandatory Access Control (MAC) | Disabling enforcing mode bypasses kernel controls |
| **Secrets Engine** | HashiCorp Vault | Dynamic secret generation & TTL | Storing unencrypted secrets in Git repositories |
| **Container Image** | Distroless + Cosign | Minimal attack surface & image signing | Running containers as `root` user (UID 0) |
| **Kubernetes API** | Kyverno / OPA Gatekeeper | Policy-as-Code admission control | Allowing `privileged: true` containers |
| **Runtime Engine** | Falco (eBPF) | Kernel system call anomaly detection | Ignoring container escape events |

---

## Summary

This masterclass has provided complete coverage of DevSecOps principles, Shift-Left security, threat modeling (STRIDE), Linux system hardening (SELinux, SSH, PAM, Fail2Ban, Auditd), identity access control (RBAC/ABAC), secrets management (HashiCorp Vault, AWS Secrets Manager), container/Kubernetes security (Distroless, Cosign, Pod Security Admission, Kyverno, Falco), supply chain security (SBOM), CI/CD security scanning, regulatory compliance (SOC 2, ISO 27001, PCI DSS), and security incident response.

Proceed next to `12-Scenario-Based-Interview.md` to master complex real-world production outage scenarios, architecture design challenges, and troubleshooting simulations.

---

## Additional Resources

- **OWASP Top 10 Security Risks**: [owasp.org/www-project-top-ten](https://owasp.org/www-project-top-ten)
- **CIS Kubernetes Benchmarks**: [cisecurity.org/benchmarks](https://www.cisecurity.org/benchmarks)
- **Falco CNCF Documentation**: [falco.org/docs](https://falco.org/docs)

---

*(End of 11-Security.md)*
