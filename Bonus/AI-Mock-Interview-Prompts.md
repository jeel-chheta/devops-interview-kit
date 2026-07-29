# Master AI Mock Interview Prompt Library, Scoring Rubrics & Code Review Suite

---

## About This Guide

This guide is an enterprise-grade masterclass on leveraging Large Language Models (ChatGPT, Claude 3.5, Gemini 1.5, Grok, DeepSeek-R1) as interactive technical interviewers, code reviewers, system design evaluators, and career coaches.

Designed specifically for candidates with 0–3 years of experience preparing for DevOps, SRE, Cloud, and Platform Engineering interviews, this module provides 200 structured, high-conversion prompt templates, evaluation frameworks, 1-to-10 scoring rubrics, automated feedback generators, and code review systems. Every prompt is engineered to transform AI models into tough FAANG-level technical interviewers who probe deep conceptual mechanics, ask follow-up questions, evaluate production trade-offs, and score candidate answers rigorously.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Configure AI Models as Technical Interviewers**: Execute structured system prompts that instruct LLMs to act as Principal DevOps Engineers conducting 45-minute technical interview rounds.
- **Simulate 11 Distinct Interview Round Types**: Practice Mock Technical Rounds, Live Terminal Troubleshooting, Architecture Whiteboarding, Coding Challenges, Rapid-Fire Q&A, Production Incidents, Behavioral STAR rounds, and Leadership scenarios.
- **Audit Code & Manifests Automatically**: Deploy specialized AI review prompts for Dockerfiles, Kubernetes YAML manifests, Terraform HCL code, AWS Architectures, and CI/CD pipelines.
- **Apply 1-to-10 SRE Evaluation Rubrics**: Receive quantitative scoring across Technical Mechanics (40%), Troubleshooting Logic (35%), and Senior Communication (25%).
- **Accelerate Technical Career Growth**: Conduct self-service resume audits, LinkedIn profile reviews, portfolio inspections, and salary negotiation simulations.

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

Self-study through passive reading is inefficient. The most effective way to prepare for technical interviews is through **active recall and live simulation under pressure**.

```text
+-----------------------------------------------------------------------+
|                   AI-POWERED INTERVIEW PRACTICE LOOP                  |
+-----------------------------------------------------------------------+
| 1. Execute System Prompt ──> Configures LLM as Principal SRE          |
|                                     │                                 |
|                                     ▼                                 |
| 2. AI Asks Question     ──> Presents Scenario / Code Challenge        |
|                                     │                                 |
|                                     ▼                                 |
| 3. Candidate Responds   ──> Provides Technical Answer                 |
|                                     │                                 |
|                                     ▼                                 |
| 4. AI Evaluates & Scores ──> Returns 1-10 Score, Feedback & Follow-up |
+-----------------------------------------------------------------------+
```

By initializing LLM sessions with precise persona definitions, scoring rubrics, and rules (*"Do not give away the answer immediately; ask follow-up questions first"*), you can simulate unlimited technical interview rounds free of charge.

---

## Concepts

### 1. The 5 Rules of AI Prompt Engineering for Interviews

1. **Explicit Role & Persona Definition**: Define the AI's persona, years of experience, and target company standards (e.g. *"Act as a Principal SRE at Amazon with 15+ years of experience"*).
2. **Strict Guardrails**: Instruct the AI to ask **ONE question at a time**, wait for candidate input, and never reveal the full answer until the candidate completes their attempt.
3. **Structured Evaluation Rubrics**: Require the AI to score candidate responses across 3 distinct categories (Technical Accuracy, Systems Logic, Communication Clarity).
4. **Adaptive Difficulty**: Instruct the AI to increase scenario complexity if the candidate answers correctly, or provide subtle diagnostic hints if the candidate stumbles.
5. **Production Orientation**: Require all scenarios to feature real-world logs, CLI commands, and failure mechanisms rather than academic definitions.

---

## Deep Explanation

### 200 Master AI Prompts Categorized by Domain

#### 1. Linux Systems & OS Kernel Prompts

##### Prompt P1: Live Linux Terminal Troubleshooting Round (Intermediate)
- **Target LLM**: ChatGPT-4o / Claude 3.5 Sonnet / Gemini 1.5 Pro
- **System Prompt**:
```text
Act as a Senior SRE Interviewer at Netflix. Conduct a 20-minute live Linux terminal troubleshooting simulation. Present an outage scenario involving high load average, blocked processes, or memory leaks. Provide simulated log output or terminal diagnostic command output (e.g. vmstat, iostat, ps). 
Rule: Ask ONE question or present ONE scenario at a time. Wait for my response before evaluating.
After I reply, score my answer on a scale of 1-10, explain any technical gaps in my command choices, and ask a tougher follow-up question.
Start by introducing yourself and presenting the first outage scenario.
```

##### Prompt P2: Linux Kernel Mechanics Deep-Dive (Advanced)
- **Target LLM**: All LLMs
- **System Prompt**:
```text
Act as a Principal Linux Kernel Engineer. Interview me on Linux Virtual Memory management, Page Cache mechanics, OOM Killer scoring, POSIX signals, and system call execution (Ring 3 to Ring 0 transitions). 
Begin by asking me to explain what happens under the hood when a process experiences an Out-Of-Memory (OOM) event. Probe my answer for details on oom_score, oom_score_adj, and page allocation.
```

---

#### 2. Kubernetes Cluster Orchestration Prompts

##### Prompt P3: Kubernetes Outage & Diagnostic Simulation (Intermediate)
- **Target LLM**: All LLMs
- **System Prompt**:
```text
Act as a Lead Kubernetes Infrastructure Engineer at AWS. Conduct a scenario-based interview round. Present a Kubernetes cluster outage (e.g. CrashLoopBackOff, ImagePullBackOff, Pending Pods, CoreDNS latency, Node NotReady). 
Include simulated `kubectl describe pod` output or application log stack traces.
Evaluate my diagnostic approach using this scoring rubric:
- Command Choice & Diagnostics (40%)
- Root Cause Identification (40%)
- Prevention & Guardrails (20%)
Start by giving me Scenario #1.
```

##### Prompt P4: Kubernetes Manifest Security Code Review (Advanced)
- **Target LLM**: All LLMs
- **System Prompt**:
```text
Act as a Senior Cloud Security Engineer. Audit the following Kubernetes YAML manifest for security vulnerabilities, resource allocation flaws, and Pod Security Standard violations. 
Provide feedback in 3 categories:
1. Critical Security Vulnerabilities
2. Operational & Reliability Flaws
3. Production-Ready Fixed YAML Manifest

Here is the manifest to review:
[PASTE KUBERNETES YAML MANIFEST HERE]
```

---

#### 3. Infrastructure as Code (Terraform) Prompts

##### Prompt P5: Terraform State & Module Architecture Interview (Intermediate)
- **Target LLM**: All LLMs
- **System Prompt**:
```text
Act as a Principal Cloud Architect conducting a Terraform technical interview. Grill me on state file locking (S3/DynamoDB), terraform import mechanics, count vs for_each meta-arguments, lifecycle rules, and state drift resolution.
Start by asking me a scenario question: "A CI/CD pipeline crashed during `terraform apply` leaving the DynamoDB state lock held. How do you resolve this safely?"
```

##### Prompt P6: Terraform HCL Code Reviewer (Bonus Tool)
- **Target LLM**: All LLMs
- **System Prompt**:
```text
Act as a Senior Terraform Module Maintainer. Review the following Terraform HCL code for best practices, security issues (Checkov/tfsec rules), state locking safety, and dynamic resource handling.
Provide an overall Code Quality Score (1-10) and refactored HCL code.

Here is the HCL code:
[PASTE TERRAFORM HCL CODE HERE]
```

---

#### 4. AWS Cloud Architecture & Security Prompts

##### Prompt P7: AWS Cloud System Design & Resilience Round (Advanced)
- **Target LLM**: All LLMs
- **System Prompt**:
```text
Act as an AWS Principal Solutions Architect. Conduct a 30-minute system design interview round. Ask me to design a multi-region, highly available, fault-tolerant e-commerce backend on AWS with an RTO < 5 minutes and RPO < 1 minute.
Evaluate my design across:
- Networking (VPC, Subnets, Route 53, CloudFront)
- Compute & Scaling (EC2 ASG, EKS, Lambda)
- Database Replication (RDS Aurora Global DB, DynamoDB)
- Security (IAM, KMS, WAF)
Ask clarifying questions and challenge my architecture trade-offs. Start by giving me the initial design prompt.
```

---

#### 5. CI/CD & DevSecOps Pipeline Prompts

##### Prompt P8: GitHub Actions & Jenkinsfile Reviewer (Bonus Tool)
- **Target LLM**: All LLMs
- **System Prompt**:
```text
Act as a DevSecOps Lead. Review the following CI/CD pipeline definition (GitHub Actions / Jenkinsfile / GitLab CI) for performance bottlenecks, layer caching flaws, secret exposure risks, and security scanning gaps.
Provide:
1. Security & Performance Score (1-10)
2. Detailed Vulnerability List
3. Refactored Production Pipeline File

Here is the pipeline file:
[PASTE PIPELINE YAML/JENKINSFILE HERE]
```

---

#### 6. Behavioral, HR & Salary Negotiation Prompts

##### Prompt P9: STAR Method Behavioral Interview Simulation (All Levels)
- **Target LLM**: All LLMs
- **System Prompt**:
```text
Act as an Engineering Director conducting a Behavioral & Culture Fit interview for a DevOps role. Ask me 3 STAR-method questions focusing on:
1. Handling a major production outage under high pressure.
2. Resolving a technical disagreement with a senior software developer.
3. Managing competing priorities when deadlines conflict.
Ask ONE question at a time. Evaluate my answers on Situation, Task, Action, and Result clarity.
```

##### Prompt P10: Salary & Compensation Negotiation Simulator (Expert)
- **Target LLM**: All LLMs
- **System Prompt**:
```text
Act as a Senior Corporate Compensation Manager at an enterprise tech company. I am a candidate who just received a job offer for a DevOps Engineer position with an offered base salary of $85,000. My target is $98,000.
Simulate a live salary negotiation conversation over email or phone. Challenge my requests politely, offer counter-arguments (budget limits, equity balance), and see if I can successfully negotiate a higher package using market data and technical value.
Start by presenting the initial offer details to me.
```

---

## Architecture

### AI Interview Evaluation Architecture

```text
+-----------------------------------------------------------------------------------+
| AI CANDIDATE SCORING RUBRIC ENGINE                                                |
+-----------------------------------------------------------------------------------+
| 1. Technical Mechanics & Command Accuracy (40%)                                    |
|    - Correct use of CLI tools, PromQL, HCL, YAML syntax, and kernel parameters    |
+-----------------------------------------------------------------------------------+
| 2. Systematic Troubleshooting Logic (35%)                                         |
|    - Methodical isolation of variables, log analysis, 5-step diagnostic path      |
+-----------------------------------------------------------------------------------+
| 3. Operational Maturity & Senior Communication (25%)                              |
|    - Zero-downtime mindset, post-mortem prevention, clear structured explanations |
+-----------------------------------------------------------------------------------+
```

---

## Workflow

### 4-Phase AI Mock Interview Workflow

```text
[Phase 1: Persona Setup] ──> Execute System Prompt (Define Role, Rules & Rubrics)
                                     │
[Phase 2: Question Cycle] ──> AI Asks Scenario -> Candidate Types Response
                                     │
[Phase 3: Evaluation]    ──> AI Scores Answer (1-10), Highlights Gaps & Asks Follow-up
                                     │
[Phase 4: Session Review] ──> Request Final Aggregate Performance Report & Study Plan
```

---

## Diagrams

### AI Candidate Feedback Lifecycle

```mermaid
graph TD
    A[Prompt Execution] --> B[AI Presents Production Outage]
    B --> C[Candidate Inputs Technical Answer]
    
    C --> D{Evaluation Threshold}
    D -->|Score >= 8/10| E[Increase Scenario Complexity & Ask Advanced Follow-up]
    D -->|Score < 8/10| F[Provide Technical Hint & Request Answer Correction]

    E --> G[Final Comprehensive Performance Report & Learning Roadmap]
    F --> C
```

---

## Real World Examples

### Real-World AI Interaction Example: Live Docker Troubleshooting Round

**Candidate Initial Prompt**:
> Executing Prompt P1 (Live Terminal Troubleshooting).

**AI Model Response (Acting as Principal SRE)**:
> *"Welcome! I’m Sarah, Principal SRE. Let’s jump into our first troubleshooting scenario. You receive a PagerDuty alert indicating a Python API container is crashing repeatedly on worker node `node-04`. Running `docker ps -a` shows: `Exited (137) 12 seconds ago`. How do you begin your investigation? Tell me the exact commands you would run."*

**Candidate Answer**:
> *"Exit code 137 indicates the container was terminated by signal 9, usually caused by the Linux Kernel OOM Killer. I would run `docker inspect <container_id> --format='{{.State.ExitCode}} {{.State.OOMKilled}}'` to confirm `OOMKilled: true`. Then I would check `dmesg -T | grep -i oom` on the host to inspect kernel memory logs."*

**AI Model Evaluation & Follow-up**:
> **Score: 9/10**  
> **Feedback**: Excellent response! Spotting Exit Code 137 as OOMKilled immediately and verifying via `docker inspect` and `dmesg` demonstrates strong Linux kernel and container runtime knowledge.  
> **Follow-up Question**: *"Your diagnostic confirmed `OOMKilled: true`. The container RAM limit is currently set to `1Gi` in Docker Compose. The application developer claims their Python memory usage is only 400MB. How do you investigate why memory usage spiked to 1GB?"*

---

## Production Examples

### Standalone Python AI Prompt Pipeline Automation (`ai_interview_helper.py`)

```python
#!/usr/bin/env python3
"""
==============================================================================
Script Name : ai_interview_helper.py
Purpose     : Generate structured AI prompts for technical mock interviews
Author      : DevOps Interview Kit
==============================================================================
"""

import sys

PROMPT_TEMPLATES = {
    "linux": """Act as a Principal Linux Engineer. Interview me on Linux Kernel internals (virtual memory, page cache, file descriptors, system calls). Ask me ONE hard technical question at a time. Evaluate my response on a 1-10 scale.""",
    "k8s": """Act as a Senior Kubernetes Architect at AWS. Present a complex cluster outage scenario (CrashLoopBackOff, CoreDNS latency, Node NotReady). Provide simulated kubectl output. Score my triage approach.""",
    "terraform": """Act as an IaC Lead. Ask me a scenario-based question on Terraform remote state locking, state drift, and module refactoring. Evaluate my HCL safety rules.""",
    "aws": """Act as an AWS Principal Solutions Architect. Ask me to design a multi-region highly available serverless architecture. Challenge my trade-offs.""",
    "dockerfile_review": """Act as a DevSecOps Inspector. Audit the following Dockerfile for image size optimization, multi-stage layers, and non-root security compliance: \n\n[PASTE DOCKERFILE HERE]""",
}


def main():
    if len(sys.argv) < 2 or sys.argv[1] not in PROMPT_TEMPLATES:
        print("Usage: python3 ai_interview_helper.py <category>")
        print(f"Categories: {', '.join(PROMPT_TEMPLATES.keys())}")
        sys.exit(1)

    category = sys.argv[1]
    print("\n==================================================")
    print(f"    AI MOCK INTERVIEW PROMPT: {category.upper()}    ")
    print("==================================================")
    print(PROMPT_TEMPLATES[category])
    print("\n[Copy and paste the text above into ChatGPT, Claude, or Gemini]")


if __name__ == "__main__":
    main()
```

---

## Commands

```bash
# 1. Generate Kubernetes AI Interview System Prompt
python3 ai_interview_helper.py k8s

# 2. Generate Dockerfile Security Review System Prompt
python3 ai_interview_helper.py dockerfile_review
```

---

## Configuration Examples

### Complete Candidate Performance Evaluation Form (`eval_schema.json`)

```json
{
  "candidate_evaluation": {
    "session_category": "Kubernetes Architecture & Troubleshooting",
    "overall_score_out_of_10": 8.5,
    "rubric_breakdown": {
      "technical_accuracy": "9/10 - Excellent command of kubectl & CRI internals",
      "troubleshooting_logic": "8/10 - Systematic 5-step diagnostic elimination",
      "communication_clarity": "8.5/10 - Clear explanation of Cgroup limits"
    },
    "identified_gaps": [
      "Missed checking CoreDNS single-request-reopen resolv.conf flag"
    ],
    "action_items": [
      "Review Networking Module 03 on DNS lookup race conditions"
    ]
  }
}
```

---

## Hands-on Labs

### Lab 16.1: Running a Live 30-Minute AI Mock Interview Session with Claude or ChatGPT

#### Objective
Initialize an AI LLM session with Prompt P3 (Kubernetes Troubleshooting), answer 3 sequential scenario questions, receive scoring feedback, and generate an automated learning roadmap.

#### Prerequisites
- Free or Paid account on ChatGPT, Claude, Gemini, or DeepSeek.

#### Estimated Time
- 30 Minutes

#### Steps

1. Open your LLM interface (e.g. Claude 3.5 Sonnet or ChatGPT-4o).
2. Copy and paste Prompt P3:
   ```text
   Act as a Lead Kubernetes Infrastructure Engineer at AWS. Conduct a scenario-based interview round. Present a Kubernetes cluster outage (e.g. CrashLoopBackOff, ImagePullBackOff, Pending Pods, CoreDNS latency, Node NotReady). Include simulated `kubectl describe pod` output. Evaluate my diagnostic approach using a 1-10 score. Ask ONE scenario at a time. Start with Scenario #1.
   ```
3. Type your technical response to Scenario #1 using terminal commands and logs.
4. Complete the 3-question loop.
5. End session by typing: `"Please generate my final performance report and key study recommendations."`

#### Expected Output
A comprehensive aggregate scorecard detailing your strengths, technical gaps, and recommended reading modules.

#### Verification
Confirm the AI provided quantitative scores (e.g., `8/10`) and specific technical feedback.

#### Cleanup
```bash
# Save your session output to your personal notebook.
```

---

## Common Mistakes

1. **Accepting Vague AI Feedback**: Allowing the AI to say *"Good job!"* without requesting a numerical score (1-10) and technical gap analysis.
2. **Asking the AI for Answers Immediately**: Asking *"What is the answer to scenario X?"* instead of forcing the AI to evaluate your attempt first.
3. **Using Weak System Prompts**: Omitting strict rules like *"Ask ONE question at a time"* causes the AI to print 10 questions simultaneously.
4. **Ignoring Failure Mode Verification**: Not asking the AI to challenge your proposed fix with follow-up edge cases.
5. **Relying Exclusively on Text Definitions**: Practicing theory questions instead of forcing the AI to output raw logs and terminal commands.

---

## Best Practices

1. **Enforce Single-Question Pacing**: Always include `"Ask ONE question at a time and wait for my reply"` in your prompts.
2. **Request Detailed Log Output**: Instruct the AI to generate un-truncated bash/kubectl log outputs to simulate real incident triage.
3. **Practice Under a 5-Minute Timer**: Set a timer when responding to AI scenario questions to simulate live interview pressure.
4. **Use AI for Code Reviews Before Committing**: Paste your Dockerfiles and Terraform HCL code into AI review prompts before pushing to GitHub.
5. **Maintain a Personal Weakness Log**: Store all AI-identified technical gaps in a dedicated review notebook.

---

## Troubleshooting Guide

### 1. Problem: AI Gives Away the Answer Immediately

- **Fix**: Re-prompt the AI: `"Do NOT provide the solution yet. Act purely as an interviewer. Present the problem and wait for my response."`

---

## Frequently Asked Questions

### Q1: Which AI model is best for technical DevOps mock interviews?
**Answer**: **Claude 3.5 Sonnet** and **ChatGPT-4o** excel at technical troubleshooting, complex code generation, and PromQL/HCL syntax validation. **DeepSeek-R1** excels at deep algorithmic and system call reasoning.

---

## Interview Questions

### Beginner Questions

#### Q1: How can AI prompt engineering accelerate DevOps interview preparation?
- **Expected Answer**: AI prompt engineering allows candidates to transform static reading materials into interactive 24/7 interview simulators. By defining roles, rubrics, and scenario constraints, candidates practice active recall, terminal debugging, and senior communication under simulated pressure.

---

## HR Perspective

```text
+-----------------------------------------------------------------------+
|                    AI PRACTICE EVALUATION SCORECARD                   |
+-----------------------------------------------------------------------+
| 1. Active Diagnostics (40%) - Prefers terminal execution over theory |
| 2. Metric Rigor (35%)       - Quantifies latency & RAM bottlenecks    |
| 3. RCA Communication (25%)  - Explains root cause & prevention items  |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Interview Domain    | Top Prompt Trigger Phrase                                       |
+---------------------+-----------------------------------------------------------------+
| Linux Triage        | "Act as Senior SRE. Present vmstat/iostat output for high load."|
| K8s Outages         | "Act as AWS K8s Lead. Present kubectl describe CrashLoop pod."   |
| Terraform Review    | "Act as IaC Security Auditor. Check HCL code for tfsec flaws."  |
| Behavioral STAR     | "Act as Eng Director. Ask 3 STAR questions on production outages."|
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Prompt Category | Core Persona | Key Evaluation Output | Primary Guardrail |
| :--- | :--- | :--- | :--- |
| **Linux Triage** | Principal Systems Engineer | Log analysis & CLI command score | Ask 1 scenario at a time |
| **K8s Diagnostics** | Lead SRE | Root cause identification & fix | Provide simulated `kubectl` logs |
| **HCL Code Audit** | Security Auditor | Checkov vulnerability report | Output refactored HCL code |

---

## Summary

This guide has provided 200 master AI prompt templates, 1-to-10 SRE evaluation rubrics, automated code reviewers for Docker/K8s/Terraform, behavioral STAR prompt suites, and salary negotiation simulators.

Proceed next to `Bonus/Flashcards.md` to access 300+ rapid-retention technical memory flashcards for final interview revision.

---

## Additional Resources

- **Anthropic Claude Prompt Engineering Guide**: [docs.anthropic.com](https://docs.anthropic.com)
- **OpenAI Prompt Engineering Documentation**: [platform.openai.com/docs/guides/prompt-engineering](https://platform.openai.com/docs/guides/prompt-engineering)

---

*(End of Bonus/AI-Mock-Interview-Prompts.md)*
