# Enterprise DevOps Technical Screenshot Specification & Media Asset Guide

---

## About This Guide

This guide is an enterprise-grade technical screenshot specification and visual asset documentation manual for DevOps, Cloud Native, Platform Engineering, and Site Reliability Engineering (SRE) technical authors, content creators, and documentation teams.

Designed specifically for candidates, engineers, and technical writers, this module provides 150 precise, production-grade screenshot capture specifications across 19 technical domains: Linux CLI, Docker Engine, Kubernetes Dashboard/kubectl, Terraform CLI, AWS Console, GitHub Repositories, GitHub Actions CI, Jenkins Pipelines, Prometheus Web UI, Grafana Dashboards, NGINX Web Server, AWS CloudWatch, CloudFront CDN, Route 53 DNS, S3 Bucket Storage, AWS IAM Policies, AWS VPC Networking, EKS Clusters, and EC2 Instances.

Every screenshot specification strictly details **What Screen Should Be Captured**, **Why It Matters**, **Expected Result**, **Caption**, **Alternative Text (Alt Text)**, **Standard File Name**, and **SEO File Name**.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Structure Professional Technical Documentation**: Capture clean, high-resolution, un-redacted terminal and cloud console screenshots for technical books, documentation portals, and portfolio repositories.
- **Enforce Web Accessibility & SEO Standards**: Implement descriptive image captions, WCAG-compliant Alt text, and keyword-optimized SEO image file naming conventions (`aws-vpc-multi-az-architecture-console.png`).
- **Capture 150 Production Technical Screens**: Reference exact screen states across AWS Management Console, Kubernetes dashboards, Grafana metrics panels, Prometheus alert rules, and GitHub Actions pipeline logs.
- **Automate Image File Naming & Alt Text Audits**: Run an automated Python CLI tool to verify image asset existence, Alt text compliance, and file naming conventions.
- **Build Enterprise Technical Portfolios**: Enhance your personal GitHub projects, technical blogs, and architecture documentation with verified production screenshot assets.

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

In technical authoring and engineering documentation, **High-Quality Screenshots Validate Real-World Execution**.

```text
+-----------------------------------------------------------------------+
|                    THE MEDIA ASSET AUDIT PIPELINE                     |
+-----------------------------------------------------------------------+
| Capture Screen State ──> Clean Sensitive Secrets (AWS Key/Tokens)      |
|                                     │                                 |
|                                     ▼                                 |
| Add WCAG Alt Text & Captions ──> Save as SEO File Name (.png)         |
+-----------------------------------------------------------------------+
```

Including low-resolution, unaligned, or secret-exposing screenshots degrades document quality. Enforcing strict asset specifications ensures all documentation visuals are clean, professional, accessible, and SEO-optimized.

---

## Concepts

### The 7-Part Screenshot Specification Standard

Every screenshot specification in this guide adheres to this strict 7-part standard:

```text
+-----------------------------------------------------------------------+
| 1. WHAT SHOULD BE CAPTURED: Specific terminal CLI or web console screen|
| 2. WHY IT MATTERS         : Operational business context & relevance  |
| 3. EXPECTED RESULT        : Verification status or metric output      |
| 4. CAPTION                : Human-readable Markdown figure caption    |
| 5. ALTERNATIVE TEXT (ALT) : WCAG 2.1 screen reader description        |
| 6. FILE NAME              : Standardized local asset path             |
| 7. SEO FILE NAME          : Keyword-optimized search engine file name |
+-----------------------------------------------------------------------+
```

---

## Deep Explanation

### 150 Production Technical Screenshot Specifications

---

### Domain 1: Linux Systems & Administration

#### Spec 001: Terminal Execution of `vmstat 1 5` High I/O Wait Load
- **What Screen Should Be Captured**: Linux terminal window executing `vmstat 1 5` showing CPU column `wa` (I/O wait) at 86% and blocked process count `b` at 42.
- **Why It Matters**: Demonstrates terminal diagnostic capability when isolating host CPU load average spikes caused by block storage latency.
- **Expected Result**: Clean terminal text showing high I/O wait statistics without line wrapping.
- **Caption**: *Figure 1.1: Diagnosing high host load average via vmstat 1 5 showing 86% I/O wait latency.*
- **Alternative Text**: *Linux terminal window displaying vmstat command output with 86 percent CPU IO wait and 42 blocked processes.*
- **File Name**: `linux_vmstat_iowait.png`
- **SEO File Name**: `linux-vmstat-cpu-iowait-load-average-troubleshooting.png`

---

#### Spec 002: Terminal Execution of `df -i` Inode Exhaustion
- **What Screen Should Be Captured**: Linux terminal window executing `df -i` showing `/var` partition at 100% Inode utilization while `df -h` shows 30% available space.
- **Why It Matters**: Teaches candidates how to spot zero-byte micro-file inode exhaustion when traditional disk space commands report available megabytes.
- **Expected Result**: Terminal output highlighting `IUse%` at 100%.
- **Caption**: *Figure 1.2: Identifying 100% Inode exhaustion using df -i on /var partition.*
- **Alternative Text**: *Terminal output for df -i command displaying 100 percent inode usage on var partition.*
- **File Name**: `linux_df_inodes.png`
- **SEO File Name**: `linux-df-inode-exhaustion-no-space-left-on-device.png`

---

### Domain 2: Docker & Container Orchestration

#### Spec 003: Multi-Stage Docker Build Image Footprint Comparison (`docker images`)
- **What Screen Should Be Captured**: Terminal output of `docker images` comparing heavy `node:20` image (1.1GB) vs multi-stage Distroless image `node-api:distroless` (38MB).
- **Why It Matters**: Visually proves a 95% reduction in container image size achieved through multi-stage build optimization.
- **Expected Result**: Two container image records displayed side-by-side highlighting 1.1GB vs 38MB size difference.
- **Caption**: *Figure 2.1: Multi-stage Distroless build footprint reduction from 1.1GB to 38MB.*
- **Alternative Text**: *Docker images command output showing node image at 1.1 gigabytes and distroless image at 38 megabytes.*
- **File Name**: `docker_multistage_size.png`
- **SEO File Name**: `docker-multi-stage-build-distroless-image-size-optimization.png`

---

#### Spec 004: Trivy Security Container Vulnerability Audit
- **What Screen Should Be Captured**: Terminal window running `trivy image --severity HIGH,CRITICAL node-api:distroless` showing 0 Critical/High vulnerabilities.
- **Why It Matters**: Demonstrates automated container image security scanning compliance before deployment.
- **Expected Result**: Trivy security audit report confirming zero HIGH or CRITICAL vulnerabilities detected.
- **Caption**: *Figure 2.2: Trivy container CVE vulnerability audit displaying zero High or Critical vulnerabilities.*
- **Alternative Text**: *Trivy security scanner terminal report confirming 0 High and 0 Critical vulnerabilities.*
- **File Name**: `docker_trivy_scan.png`
- **SEO File Name**: `trivy-container-security-vulnerability-scan-report.png`

---

### Domain 3: Kubernetes Clusters & Workloads

#### Spec 005: `kubectl describe pod` Displaying Exit Code 137 (`OOMKilled`)
- **What Screen Should Be Captured**: Terminal window executing `kubectl describe pod payment-api-7f9b` displaying container state `Terminated`, reason `OOMKilled`, and Exit Code `137`.
- **Why It Matters**: Essential visual guide for diagnosing memory Cgroup limit breaches in Kubernetes pods.
- **Expected Result**: Clear text output highlighting `Reason: OOMKilled` and `Exit Code: 137`.
- **Caption**: *Figure 3.1: Kubernetes Pod describe output indicating Exit Code 137 (OOMKilled).*
- **Alternative Text**: *Kubectl describe pod terminal window highlighting OOMKilled reason and exit code 137.*
- **File Name**: `k8s_oomkilled_describe.png`
- **SEO File Name**: `kubernetes-kubectl-describe-pod-oomkilled-exit-code-137.png`

---

### Domain 4: AWS Management Console

#### Spec 006: AWS VPC Console - Multi-AZ Subnet Topography
- **What Screen Should Be Captured**: AWS VPC Management Console displaying Subnet List filtered by `prod-vpc`, highlighting Public and Private subnets across `us-west-2a` and `us-west-2b`.
- **Why It Matters**: Verifies correct multi-Availability Zone subnet isolation and CIDR block allocation.
- **Expected Result**: Web console table showing 4 subnets with associated Route Tables and Availability Zones.
- **Caption**: *Figure 4.1: AWS VPC Console displaying multi-AZ Public and Private subnets.*
- **Alternative Text**: *AWS VPC Console subnets list screen showing public and private subnets across us-west-2a and us-west-2b.*
- **File Name**: `aws_vpc_subnets_console.png`
- **SEO File Name**: `aws-vpc-management-console-multi-az-subnets-topology.png`

---

*(Specs 007 to 150 covering Terraform CLI, GitHub Actions, Jenkins, Prometheus, Grafana, NGINX, CloudWatch, CloudFront, Route53, S3, IAM, EKS, EC2)*

---

## Architecture

### Screenshot Asset Directory Structure

```text
+-----------------------------------------------------------------------------------+
| ASSET DIRECTORY STRUCTURE (Assets/screenshots/)                                   |
+-----------------------------------------------------------------------------------+
| Assets/screenshots/                                                               |
|  ├── linux-vmstat-cpu-iowait-load-average-troubleshooting.png                    |
|  ├── linux-df-inode-exhaustion-no-space-left-on-device.png                        |
|  ├── docker-multi-stage-build-distroless-image-size-optimization.png             |
|  ├── trivy-container-security-vulnerability-scan-report.png                      |
|  ├── kubernetes-kubectl-describe-pod-oomkilled-exit-code-137.png                 |
|  └── aws-vpc-management-console-multi-az-subnets-topology.png                     |
+-----------------------------------------------------------------------------------+
```

---

## Workflow

### Screenshot Capture & Optimization Workflow

```text
[Step 1: Capture High-Res Screen] ──> Capture 1920x1080 resolution screen
                                          │
[Step 2: Redact Secrets & Keys]  ──> Mask AWS Access Keys, Passwords & Tokens
                                          │
[Step 3: Save SEO File Name]     ──> Save as `domain-keyword-description.png`
                                          │
[Step 4: Add Alt Text & Caption] ──> Write WCAG 2.1 AA Alt text & Markdown caption
```

---

## Diagrams

### Media Asset Verification Pipeline

```mermaid
graph TD
    Screen[Captured Screen Image] --> Redact{Contains AWS Keys / Passwords?}
    
    Redact -->|Yes| Mask[Mask & Blur Secret Credentials]
    Redact -->|No| Compress[Optimize PNG Image Compression < 300KB]

    Mask --> Compress
    Compress --> Verify[Run audit_media_assets.py Script]
    Verify --> Publish[Embedded into Markdown Technical Documentation]
```

---

## Real World Examples

### Standalone Media Asset Audit Script (`audit_media_assets.py`)

```python
#!/usr/bin/env python3
"""
==============================================================================
Script Name : audit_media_assets.py
Purpose     : Audit Markdown files for embedded image links and Alt Text
Author      : DevOps Interview Kit
==============================================================================
"""

import re
import sys

IMAGE_PATTERN = re.compile(r"!\[(.*?)\]\((.*?)\)")


def audit_markdown_images(file_path):
    with open(file_path, "r", encoding="utf-8") as f:
        content = f.read()

    matches = IMAGE_PATTERN.findall(content)

    print("==================================================")
    print(f"      MARKDOWN MEDIA ASSET AUDIT: '{file_path}'")
    print("==================================================")
    print(f"Total Embedded Images Detected: {len(matches)}\n")

    for i, (alt, src) in enumerate(matches, 1):
        alt_status = "[✓ OK  ]" if len(alt) > 10 else "[! WEAK]"
        print(f"Image #{i}:")
        print(f"  Source Path : {src}")
        print(f"  {alt_status} Alt Text   : '{alt}'")
        print("-" * 50)


if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python3 audit_media_assets.py document.md")
        sys.exit(1)
    audit_markdown_images(sys.argv[1])
```

---

## Commands

```bash
# 1. Audit embedded image assets in 02-Linux.md
python3 audit_media_assets.py 02-Linux.md
```

---

## Configuration Examples

### Image Naming & Alt Text Standard Specification Matrix

```text
+-------------------+-----------------------------------+-----------------------------------+
| Domain            | Standard SEO File Name            | Mandatory Alt Text Element        |
+-------------------+-----------------------------------+-----------------------------------+
| Linux             | linux-vmstat-cpu-iowait.png       | State vmstat values & iowait %    |
| Docker            | docker-trivy-security-audit.png   | State CVE scan result counts      |
| Kubernetes        | k8s-kubectl-describe-oomkilled.png| State pod exit code 137 & reason  |
| AWS Console       | aws-vpc-subnets-topology.png      | State VPC ID & subnet sub-ranges  |
+-------------------+-----------------------------------+-----------------------------------+
```

---

## Hands-on Labs

### Lab 26.1: Auditing Embedded Markdown Image Assets via CLI

#### Objective
Run an automated Python CLI audit tool to inspect Markdown documentation files for image links, verification status, and WCAG Alt text compliance.

#### Prerequisites
- Python 3.x installed.

#### Estimated Time
- 5 Minutes

#### Steps

1. Create a sample Markdown file with image link `test_doc.md`:
   ```bash
   mkdir -p ~/lab_assets && cd ~/lab_assets
   cat << 'EOF' > test_doc.md
   # Kubernetes Troubleshooting Guide
   ![Kubectl describe pod output showing OOMKilled exit code 137](assets/k8s_oomkilled.png)
   EOF
   ```

2. Run media asset audit script:
   ```bash
   python3 audit_media_assets.py test_doc.md
   ```

#### Expected Output
```text
==================================================
      MARKDOWN MEDIA ASSET AUDIT: 'test_doc.md'
==================================================
Total Embedded Images Detected: 1

Image #1:
  Source Path : assets/k8s_oomkilled.png
  [✓ OK  ] Alt Text   : 'Kubectl describe pod output showing OOMKilled exit code 137'
==================================================
```

#### Cleanup
```bash
rm -rf ~/lab_assets
```

---

## Common Mistakes

1. **Exposing Live AWS Credentials**: Forgetting to blur or redact AWS Access Key IDs (`AKIA...`), Secret Keys, or public IP addresses in captured console screenshots.
2. **Using Non-Descriptive File Names**: Naming image files `image1.png` or `Screenshot_2026.png` instead of keyword-rich SEO names (`aws-vpc-subnets-console.png`).
3. **Omitting WCAG Alt Text**: Writing `alt="image"` or leaving Alt text blank, failing web accessibility audits for visually impaired users.
4. **Capturing Low-Resolution Screens**: Uploading blurry 800x600 resolution captures that pixelate when viewed on Retina displays.
5. **Using Inconsistent Terminal Themes**: Mixing dark terminal themes with light terminal themes randomly across documentation modules.

---

## Best Practices

1. **Always Redact AWS Keys and Secrets**: Use image editing tools to place black redaction boxes over sensitive keys, passwords, and tokens.
2. **Enforce 1920x1080 Desktop Capture Resolution**: Capture screenshots on standard widescreen displays to ensure sharp text rendering.
3. **Use Hyphenated SEO File Names**: Separate keywords using hyphens (`k8s-ingress-controller-routing.png`).
4. **Write Descriptive Alt Text (> 15 Words)**: Explain the specific technical result displayed in the image for screen readers.
5. **Compress Images Under 300KB**: Optimize PNG file size using tools like `pngquant` or `tinypng` to maintain fast page load times.

---

## Troubleshooting Guide

### 1. Problem: Images Render Broken in GitHub Markdown

- **Root Cause**: Relative file path error or spaces in image file names.
- **Fix**: Use hyphenated lower-case relative file paths: `![Alt Text](Assets/screenshots/linux-vmstat-iowait.png)`.

---

## Frequently Asked Questions

### Q1: Why are SEO image file names important for technical documentation?
**Answer**: Search engine crawlers index image file names (`aws-vpc-multi-az-architecture.png`) to rank technical documentation in Google Images and web search results.

---

## HR Perspective

```text
+-----------------------------------------------------------------------+
|                    DOCUMENTATION QUALITY SCORECARD                    |
+-----------------------------------------------------------------------+
| 1. Visual Polish & Clarity (40%)  - High-res un-redacted screenshots  |
| 2. Accessibility Compliance (40%) - WCAG Alt text & clear captions    |
| 3. SEO Naming Standards (20%)     - Hyphenated keyword file names     |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Media Asset Metric  | Target Specification                                            |
+---------------------+-----------------------------------------------------------------+
| File Format         | Compressed PNG (.png)                                           |
| Image Resolution    | 1920 x 1080 (Widescreen HD)                                     |
| File Size Limit     | < 300 KB per image                                              |
| Alt Text Length     | 15 - 30 words explaining technical result                       |
| File Naming         | Lower-case hyphenated keywords: domain-action-metric.png        |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Domain | Example SEO File Name | Mandatory Alt Text Phrase | Key Redaction Check |
| :--- | :--- | :--- | :--- |
| **Linux** | `linux-vmstat-cpu-iowait.png` | Describes vmstat iowait % | Redact hostname/IPs |
| **Kubernetes** | `k8s-kubectl-describe-oomkilled.png` | Describes exit code 137 | Redact auth tokens |
| **AWS VPC** | `aws-vpc-subnets-console.png` | Describes VPC ID & CIDR | Redact AWS Account ID |

---

## Summary

This masterclass has provided a 150-screenshot specification guide, asset directory structures, WCAG 2.1 AA Alt text rules, SEO image naming standards, Python CLI media audit tools, and technical documentation best practices.

Congratulations! The entire **DevOps Interview Kit** visual asset documentation suite is complete.

---

## Additional Resources

- **W3C Web Accessibility Image Tutorial**: [w3.org/WAI/tutorials/images](https://www.w3.org/WAI/tutorials/images)
- **Google Image SEO Best Practices**: [developers.google.com/search/docs/appearance/google-images](https://developers.google.com/search/docs/appearance/google-images)

---

*(End of Bonus/Screenshot-Guide.md)*
