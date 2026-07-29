# Enterprise CI/CD Automation, Delivery Pipelines, Blue/Green, Canary & GitOps Masterclass (0–3 YOE)

---

## About This Guide

This guide is an enterprise-grade masterclass on Continuous Integration (CI), Continuous Delivery (CD), Continuous Deployment, modern pipeline architecture, GitHub Actions, Jenkins Declarative Pipelines, GitLab CI, Deployment Strategies (Blue/Green, Canary, Rolling), DevSecOps security scanning, Artifact Management, and GitOps continuous delivery with ArgoCD.

Designed specifically for candidates with 0–3 years of experience preparing for DevOps, SRE, Cloud, and Platform Engineering technical interviews, this module covers pipeline mechanics from basic code linting up to zero-downtime progressive delivery and automated post-deployment rollback verification. Every concept is accompanied by deep technical mechanics, ASCII/Mermaid architecture diagrams, copy-paste executable pipeline code files, hands-on lab exercises, and detailed interview question solutions.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Understand CI/CD & Delivery Spectrum**: Differentiate Continuous Integration, Continuous Delivery (manual gate approval to prod), and Continuous Deployment (automated deployment to prod), Shift-Left testing, and GitOps practices.
- **Architect Robust Multi-Stage Pipelines**: Design 7-stage software delivery pipelines: Code Checkout -> Lint & SAST Scan -> Unit/Integration Test -> Build & Containerize -> Image/Dependency Security Scan -> Deploy -> Automated Verification & Rollback.
- **Master Leading CI/CD Platforms**: Write production-grade GitHub Actions workflows (`.github/workflows/*.yml`), Jenkins Declarative `Jenkinsfile` scripts, and GitLab CI manifests (`.gitlab-ci.yml`).
- **Implement Progressive Deployment Strategies**: Execute Rolling Updates, Blue/Green environment swaps, Canary progressive traffic shifting (10% -> 50% -> 100%), and Feature Flag toggling.
- **Integrate DevSecOps & Security Scanning**: Automate Static Application Security Testing (SonarQube), Container Vulnerability Scanning (Trivy), Open Source Dependency Scanning (Snyk), and Secret Leakage Detection (Gitleaks).
- **Orchestrate GitOps Delivery with ArgoCD**: Implement declarative, pull-based Kubernetes continuous delivery using ArgoCD controllers monitoring Git infrastructure repositories.
- **Troubleshoot Pipeline & Deployment Failures**: Diagnose broken pipeline builds, Docker layer cache misses, Kubernetes deployment rollouts, permission errors, and failed automated rollbacks.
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

Continuous Integration (CI) and Continuous Delivery (CD) form the operational engine of modern DevOps. By replacing manual SSH server deployments with automated, reproducible software pipelines, organizations accelerate release velocity while dramatically lowering production outage risks.

```text
+-----------------------------------------------------------------------+
|                    THE CONTINUOUS DELIVERY SPECTRUM                   |
+-----------------------------------------------------------------------+
| CONTINUOUS INTEGRATION (CI)                                           |
| Code Commit ──> Automated Build ──> Unit Test ──> Security Scan       |
+-----------------------------------------------------------------------+
| CONTINUOUS DELIVERY (CD)                                              |
| Build Artifact ──> Deploy to Staging ──> Integration Test ──> [Manual Approval Gate] ──> Production
+-----------------------------------------------------------------------+
| CONTINUOUS DEPLOYMENT                                                 |
| Build Artifact ──> Deploy to Staging ──> Automated Verification ───────> Automated Production Deploy
+-----------------------------------------------------------------------+
```

Modern pipelines do not merely copy files to servers; they validate code syntax, scan for zero-day vulnerabilities, build immutable container images, execute tests, provision infrastructure via Terraform, and verify service health metrics post-deployment.

---

## Concepts

### 1. Progressive Deployment Strategies

```text
1. ROLLING UPDATE (Default K8s Strategy)
   [ Pod v1 ] [ Pod v1 ] [ Pod v1 ] ──> Replace one by one ──> [ Pod v2 ] [ Pod v2 ] [ Pod v2 ]

2. BLUE / GREEN DEPLOYMENT (Instant Switchboard)
   [ Blue Environment (v1 - Active Traffic) ]  <── Load Balancer Router
   [ Green Environment (v2 - Idle Testing)  ]  ──> Swap Router to Green instantly!

3. CANARY DEPLOYMENT (Progressive Traffic Shifting)
   [ Primary Version v1 (90% Traffic) ]
   [ Canary Version  v2 (10% Traffic) ] ──> Monitor Error Rates ──> Promote to 100%
```

| Deployment Strategy | Downtime | Resource Overhead | Rollback Speed | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Rolling Update** | Zero Downtime | Minimal (+25% surge) | Slow (Sequential pod replacement) | Standard stateless microservices |
| **Blue/Green** | Zero Downtime | High (100% duplicate infrastructure) | Instant (Swap load balancer listener) | Critical monoliths, DB schema shifts |
| **Canary** | Zero Downtime | Minimal (+10% surge) | Fast (Route traffic back to 100% v1) | High-scale user-facing applications |
| **Recreate** | Brief Downtime | Zero (Terminate v1 before v2) | Slow (Re-launch environment) | Legacy stateful batch workloads |

---

### 2. Push-Based vs. Pull-Based (GitOps) Delivery

- **Push-Based CI/CD** (e.g. Jenkins, GitHub Actions): The CI server executes scripts with elevated cloud credentials to *push* code/manifest changes into production servers or Kubernetes APIs.
- **Pull-Based GitOps** (e.g. ArgoCD, FluxCD): An agent runs *inside* the Kubernetes cluster, continuously monitoring a Git repository. When changes occur in Git, the cluster agent *pulls* the desired state and applies it locally. Credentials never leave the cluster.

---

## Deep Explanation

### 1. The 7-Stage Enterprise CI/CD Pipeline Architecture

```text
[ 1. Commit ] ──> Code push to Git triggers Webhook
      │
      ▼
[ 2. Lint & SAST ] ──> Run SonarQube & Checkov static code analysis
      │
      ▼
[ 3. Unit Test ] ──> Run unit tests & coverage checks (Reject if < 80%)
      │
      ▼
[ 4. Build & Scan ] ──> Build Docker Image & run Trivy vulnerability scan
      │
      ▼
[ 5. Push Artifact ] ──> Push image to AWS ECR / GHCR with git SHA tag
      │
      ▼
[ 6. Deploy to Staging ] ──> Update GitOps repo manifest / Helm chart
      │
      ▼
[ 7. Canary / Prod Deploy ] ──> Progressive release + Automated Metric Verification
```

---

## Architecture

### Enterprise DevSecOps Pipeline & GitOps Delivery Architecture

```text
                                +---------------------------+
                                | Developer Workspace       |
                                | git commit & git push     |
                                +-------------┬-------------+
                                              │ Webhook Trigger
                                              ▼
+-----------------------------------------------------------------------------------+
| CI PIPELINE ENGINE (GitHub Actions / Jenkins / GitLab CI)                          |
|                                                                                   |
|  +-------------------+    +--------------------+    +--------------------------+  |
|  | Stage 1: Checkout | ──>| Stage 2: SAST Scan | ──>| Stage 3: Unit Tests      |  |
|  | (git clone)       |    | (SonarQube/Snyk)   |    | (npm test / pytest)      |  |
|  +-------------------+    +--------------------+    +------------┬-------------+  |
|                                                                  │                |
|  +-------------------+    +--------------------+                 │                |
|  | Stage 5: Push ECR | <──| Stage 4: Trivy Scan| <─────────────────┘                |
|  | (Image SHA Tag)   |    | (CVE Audit)        |                                    |
|  +---------┬---------+    +--------------------+                                    |
+------------┼----------------------------------------------------------------------+
             │ Update GitOps K8s Manifest Repo (Pull Request)
             ▼
+-----------------------------------------------------------------------------------+
| GITOPS MANIFEST REPOSITORY (GitHub / GitLab)                                       |
| - Desired State: deployment.yaml (Image: api-service:sha-e7a910f)                 |
+--------------------------------------------┬--------------------------------------+
                                             │ Continuous Sync Inspection (5s)
                                             ▼
+-----------------------------------------------------------------------------------+
| KUBERNETES PRODUCTION CLUSTER                                                     |
|  +-----------------------------------------------------------------------------+  |
|  | ArgoCD GitOps Controller (In-Cluster)                                       |  |
|  | - Pulls desired state from Git, compares with live cluster state              |  |
|  | - Performs Progressive Canary Rollout + Prometheus Metric Health Check      |  |
|  +-----------------------------------------------------------------------------+  |
+-----------------------------------------------------------------------------------+
```

---

## Workflow

### 1. Automated Canary Rollout & Metric Verification Workflow

```text
[ Deploy Canary: 10% Traffic ] ──> Route 10% users to Version 2 Pods
                                           │
                                           ▼
                      [ Prometheus Metric Verification Window (10 Mins) ]
                                           │
       +-----------------------------------+-----------------------------------+
       │                                                                       │
       ▼ (HTTP 5xx Error Rate < 0.5% & Latency < 200ms)                        ▼ (HTTP 5xx > 1% OR Latency Spike)
[ Promote Canary: 50% -> 100% Traffic ]                                 [ AUTOMATED ROLLBACK ]
- Update Load Balancer routing to 100% v2                               - Immediately revert router to 100% v1
- Terminate old v1 pods                                                 - Send PagerDuty / Slack Alert
```

---

## Diagrams

### Progressive Canary Traffic Shifting Mechanics

```mermaid
graph TD
    Client[User Traffic] --> Router[Ingress Controller / Load Balancer]
    
    subgraph Traffic Splitter
        Router -->|90% Traffic| V1[Stable Version 1.0 - 9 Replicas]
        Router -->|10% Traffic| V2[Canary Version 2.0 - 1 Replica]
    end

    V2 -->|Prometheus Metrics| Metrics{Error Rate > 0.5%?}
    Metrics -->|No: Promote| Promote[Scale V2 to 100% & Remove V1]
    Metrics -->|Yes: Rollback| Abort[Route 100% Traffic to V1 Instantly]
```

---

## Real World Examples

### Real-World Example 1: Resolving Docker Layer Cache Misses in GitHub Actions Pipelines

**Scenario**: A GitHub Actions CI pipeline takes **14 minutes** to run because `docker build` re-downloads 800MB of npm dependencies on every single pull request push.

**Root Cause Analysis**:
1. The Dockerfile copied all application code *before* running `npm install`:
   ```dockerfile
   # BAD Dockerfile Layer Order
   COPY . .
   RUN npm install
   ```
2. Any minor edit to `README.md` or a source code file invalidated the Docker layer cache at `COPY . .`, forcing `RUN npm install` to execute from scratch every build.
3. Resolution: Reordered Dockerfile instructions to leverage BuildKit cache and GitHub Actions Cache backend (`type=gha`):
   ```dockerfile
   # GOOD Dockerfile Layer Order
   COPY package*.json ./
   RUN npm ci
   COPY . .
   ```
4. Pipeline runtime dropped from **14 minutes to 45 seconds**.

---

### Real-World Example 2: Preventing Broken Production Deployments Using Helm Rollback Hooks

**Scenario**: A Helm deployment updated a production microservice to version `v2.1.0`. The new image had a broken database connection string, causing pods to crash.

**Root Cause Analysis**:
1. The CI pipeline ran `helm upgrade --install` without passing the `--wait` and `--atomic` flags.
2. Helm updated the deployment manifest in Kubernetes and immediately marked the pipeline step as "SUCCESS", even though pods were trapped in `CrashLoopBackOff`.
3. Resolution: Updated CI pipeline script:
   ```bash
   helm upgrade --install api-service ./chart \
     --namespace production \
     --wait \
     --timeout 5m0s \
     --atomic
   ```
   *`--atomic` forces Helm to automatically purge and rollback the release to the previous working revision if pods fail readiness checks within 5 minutes.*

---

## Production Examples

### 1. Enterprise Production GitHub Actions Workflow (`.github/workflows/production-cd.yml`)

```yaml
# ==============================================================================
# Enterprise GitHub Actions Production Delivery Pipeline
# File: .github/workflows/production-cd.yml
# Features: Lint, SAST, Unit Test, Trivy Security, Multi-Stage Build, GitOps Update
# ==============================================================================

name: Enterprise Production CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

permissions:
  contents: write
  id-token: write
  security-events: write

jobs:
  security-and-test:
    name: Lint, Test & SAST Audit
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Source Code
        uses: actions/checkout@v4

      - name: Setup Node.js Environment
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install Dependencies
        run: npm ci

      - name: Execute Linter
        run: npm run lint

      - name: Execute Unit Tests with Coverage
        run: npm test -- --coverage

      - name: Run Gitleaks Secret Scanner
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  build-and-scan:
    name: Docker Build & Trivy CVE Scan
    needs: security-and-test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    outputs:
      image_tag: ${{ steps.meta.outputs.version }}

    steps:
      - name: Checkout Source Code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: actions/setup-buildx-action@v3

      - name: Log in to AWS ECR via OIDC Role
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-ecr-role
          aws-region: us-west-2

      - name: Log in to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Extract Metadata Tags
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ steps.login-ecr.outputs.registry }}/api-service
          tags: |
            type=sha,format=long
            type=ref,event=branch

      - name: Build Container Image
        uses: docker/build-push-action@v5
        with:
          context: .
          load: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Run Trivy Security Vulnerability Scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ steps.login-ecr.outputs.registry }}/api-service:${{ steps.meta.outputs.version }}
          format: 'table'
          exit-code: '1'
          ignore-unfixed: true
          severity: 'CRITICAL,HIGH'

      - name: Push Container Image to ECR
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha

  gitops-deploy:
    name: Update GitOps Deployment Manifest
    needs: build-and-scan
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Checkout GitOps Repository
        uses: actions/checkout@v4
        with:
          repository: 'organization/gitops-k8s-manifests'
          token: ${{ secrets.GITOPS_PAT }}

      - name: Update Image Tag in Deployment Manifest
        run: |
          sed -i "s|image: .*|image: 123456789012.dkr.ecr.us-west-2.amazonaws.com/api-service:${{ needs.build-and-scan.outputs.image_tag }}|g" overlays/production/deployment.yaml
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git commit -am "chore(cd): update api-service image to ${{ needs.build-and-scan.outputs.image_tag }}"
          git push origin main
```

---

### 2. Enterprise Production Declarative `Jenkinsfile` (`Jenkinsfile`)

```groovy
// ==============================================================================
// Enterprise Jenkins Declarative Pipeline Script
// File: Jenkinsfile
// ==============================================================================

pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
metadata:
  labels:
    component: jenkins-agent
spec:
  containers:
  - name: node
    image: node:20-alpine
    command: ['cat']
    tty: true
  - name: docker
    image: docker:24-cli
    command: ['cat']
    tty: true
    volumeMounts:
    - mountPath: /var/run/docker.sock
      name: docker-sock
  volumes:
  - name: docker-sock
    hostPath:
      path: /var/run/docker.sock
'''
        }
    }

    environment {
        APP_NAME    = 'billing-service'
        REGISTRY    = '123456789012.dkr.ecr.us-west-2.amazonaws.com'
        IMAGE_TAG   = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
        CRED_ID     = 'aws-ecr-credentials'
    }

    options {
        timeout(time: 1, unit: 'HOURS')
        disableConcurrentBuilds()
        ansiColor('xterm')
        buildDiscarder(logRotator(numToKeepStr: '30'))
    }

    stages {
        stage('Lint & Unit Test') {
            steps {
                container('node') {
                    sh 'npm ci'
                    sh 'npm run lint'
                    sh 'npm test'
                }
            }
        }

        stage('Build & Push Container') {
            steps {
                container('docker') {
                    sh "docker build -t ${REGISTRY}/${APP_NAME}:${IMAGE_TAG} ."
                    withCredentials([usernamePassword(credentialsId: env.CRED_ID, usernameVariable: 'AWS_USER', passwordVariable: 'AWS_PASS')]) {
                        sh "docker login -u ${AWS_USER} -p ${AWS_PASS} ${REGISTRY}"
                        sh "docker push ${REGISTRY}/${APP_NAME}:${IMAGE_TAG}"
                    }
                }
            }
        }

        stage('Deploy to Staging') {
            steps {
                sh "kubectl set image deployment/${APP_NAME} ${APP_NAME}=${REGISTRY}/${APP_NAME}:${IMAGE_TAG} -n staging"
                sh "kubectl rollout status deployment/${APP_NAME} -n staging --timeout=300s"
            }
        }

        stage('Manual Production Gate') {
            steps {
                timeout(time: 2, unit: 'HOURS') {
                    input message: "Approve deployment of ${APP_NAME}:${IMAGE_TAG} to Production?", ok: "Deploy to Prod"
                }
            }
        }

        stage('Deploy to Production') {
            steps {
                sh "kubectl set image deployment/${APP_NAME} ${APP_NAME}=${REGISTRY}/${APP_NAME}:${IMAGE_TAG} -n production"
                sh "kubectl rollout status deployment/${APP_NAME} -n production --timeout=300s"
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        failure {
            slackSend(channel: '#devops-alerts', color: 'danger', message: "FAILED: Job ${env.JOB_NAME} [${env.BUILD_NUMBER}]")
        }
        success {
            slackSend(channel: '#devops-deployments', color: 'good', message: "SUCCESS: Deployed ${env.JOB_NAME} [${env.BUILD_NUMBER}] to Production")
        }
    }
}
```

---

## Commands

### 30+ Essential CI/CD CLI Diagnostic Commands

```bash
# 1. Inspect GitHub Actions runner workflow executions
gh run list --limit 10

# 2. View live streaming log of active GitHub Actions workflow run
gh run watch <run_id>

# 3. Re-run failed jobs in GitHub Actions workflow
gh run rerun <run_id> --failed

# 4. Trigger manual repository dispatch workflow event
gh workflow run production-cd.yml -f environment=staging

# 5. Inspect Jenkins job build console logs
curl -u "admin:api_token" http://jenkins.example.com/job/my-pipeline/lastBuild/consoleText

# 6. Trigger Jenkins pipeline build via HTTP API
curl -X POST -u "admin:api_token" http://jenkins.example.com/job/my-pipeline/build

# 7. Check ArgoCD application sync status
argocd app get api-service

# 8. Trigger manual ArgoCD sync to force cluster state to match Git
argocd app sync api-service

# 9. Hard refresh ArgoCD Git repository cache
argocd app get api-service --refresh

# 10. Perform ArgoCD rollback to previous Git revision
argocd app rollback api-service <revision_number>

# 11. Run Trivy container vulnerability scanner returning non-zero exit code on criticals
trivy image --exit-code 1 --severity CRITICAL registry/app:v1.0

# 12. Run Gitleaks secret scanner on local repository history
gitleaks detect --source . -v

# 13. Run SonarQube CLI scanner
sonar-scanner -Dsonar.projectKey=my-app -Dsonar.sources=. -Dsonar.host.url=http://localhost:9000

# 14. Check Helm release status in cluster
helm status api-service -n production

# 15. Execute atomic Helm upgrade with 5-minute timeout
helm upgrade --install api-service ./chart -n production --wait --timeout 5m0s --atomic
```

---

## Configuration Examples

### Production GitLab CI Configuration (`.gitlab-ci.yml`)

```yaml
# ==============================================================================
# Enterprise GitLab CI/CD Pipeline Manifest
# File: .gitlab-ci.yml
# ==============================================================================

stages:
  - test
  - build
  - deploy

variables:
  DOCKER_DRIVER: overlay2
  IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

cache:
  paths:
    - .npm/

unit_test:
  stage: test
  image: node:20-alpine
  script:
    - npm ci --cache .npm --prefer-offline
    - npm run lint
    - npm test

docker_build:
  stage: build
  image: docker:24.0-dind
  services:
    - docker:24.0-dind
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG
  only:
    - main

deploy_staging:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl set image deployment/api-service api-service=$IMAGE_TAG -n staging
    - kubectl rollout status deployment/api-service -n staging
  only:
    - main
```

---

## Hands-on Labs

### Lab 9.1: Setting Up a GitOps Pull-Based Delivery Pipeline with ArgoCD and Kubernetes

#### Objective
Install ArgoCD in a local Kubernetes cluster, connect a Git repository containing Kubernetes manifests, and observe automated cluster sync upon code push.

#### Prerequisites
- Minikube, Kind, or EKS cluster running.
- `kubectl` and `argocd` CLI tools installed.

#### Estimated Time
- 25 Minutes

#### Steps

1. Install ArgoCD in the Kubernetes cluster:
   ```bash
   kubectl create namespace argocd
   kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   kubectl wait --for=condition=Available deployment/argocd-server -n argocd --timeout=300s
   ```

2. Access ArgoCD API server via port-forwarding:
   ```bash
   kubectl port-forward svc/argocd-server -n argocd 8080:443 &
   ARGO_PASS=$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d)
   echo "ArgoCD Initial Admin Password: ${ARGO_PASS}"
   ```

3. Log in via ArgoCD CLI:
   ```bash
   argocd login localhost:8080 --username admin --password ${ARGO_PASS} --insecure
   ```

4. Create an ArgoCD Application tracking a public sample repository:
   ```bash
   argocd app create guestbook \
     --repo https://github.com/argoproj/argocd-example-apps.git \
     --path guestbook \
     --dest-server https://kubernetes.default.svc \
     --dest-namespace default \
     --sync-policy automated \
     --auto-prune \
     --self-heal
   ```

5. Trigger initial sync:
   ```bash
   argocd app sync guestbook
   ```

#### Expected Output
```text
Name:               guestbook
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          default
URL:                https://localhost:8080/applications/guestbook
Status:             Healthy
Sync Status:        Synced to master (53e2802)
```

#### Verification
Verify Pods created by ArgoCD in the default namespace:
```bash
kubectl get pods -l app=guestbook
```

#### Cleanup
```bash
argocd app delete guestbook --yes
kubectl delete namespace argocd
```

---

## Common Mistakes

Here are the top 5 CI/CD pipeline mistakes made by junior DevOps candidates:

1. **Hardcoding Plaintext Credentials in Pipeline Scripts**: Storing passwords or access keys directly in `.github/workflows/*.yml` or `Jenkinsfile`. Always use GitHub Secrets, Jenkins Credentials Store, or Vault OIDC.
2. **Omitting Build & Test Caching**: Downloading fresh npm/pip dependencies on every run. Always configure workflow caching (`actions/setup-node` with `cache: 'npm'`).
3. **Not Using Floating Image Tags or Immutable SHA Commit Tags**: Using `latest` as container image tags in pipelines. Always tag container images with the explicit Git commit SHA (`$GITHUB_SHA`).
4. **Deploying Without Automated Post-Deployment Verification**: Marking pipelines as "SUCCESS" as soon as `kubectl apply` completes without waiting for pod readiness checks (`kubectl rollout status`).
5. **Granting Over-Privileged Cloud Keys to CI Runners**: Attaching AdministratorAccess IAM keys to GitHub Actions runners. Use AWS OIDC federated roles with least-privilege policies.

---

## Best Practices

1. **Adopt GitOps for Kubernetes Deployments**: Use pull-based delivery (ArgoCD/FluxCD) instead of pushing from CI runners, keeping production credentials safely inside the cluster.
2. **Implement OIDC Short-Lived Credentials**: Eliminate static AWS IAM Access Keys in CI runners by configuring OpenID Connect (OIDC) federated role assumption.
3. **Shift Security Scans Left**: Execute secret detection (`gitleaks`), dependency scans (`snyk`), and SAST audits before container image compilation.
4. **Enforce Matrix Build Testing**: Test software against multiple language runtime versions (Node 18, 20, 22) and OS platforms in parallel.
5. **Always Configure Automated Pipeline Timeouts**: Prevent stuck or hanging build jobs from consuming paid CI runner minutes indefinitely by setting `timeout-minutes: 30`.

---

## Troubleshooting Guide

### 1. Problem: GitHub Actions Pipeline Fails with `Error: Process completed with exit code 128` during Git Checkout

- **Symptoms**: Pipeline steps fail at `actions/checkout@v4` with SSH / Git authentication error.
- **Root Cause**: Invalid Personal Access Token (PAT), missing SSH key, or submodules configured with private URLs without authentication credentials.
- **Diagnosis**: Inspect job step log output for `Repository not found` or `Permission denied (publickey)`.
- **Fix**: Update GitHub Actions workflow step passing secret token:
  ```yaml
  - uses: actions/checkout@v4
    with:
      token: ${{ secrets.GITOPS_PAT }}
      submodules: recursive
  ```

---

### 2. Problem: ArgoCD Application Out of Sync (`OutOfSync` / `Degraded`)

- **Symptoms**: ArgoCD dashboard displays `OutOfSync` status for application; changes pushed to Git are not reflected in cluster.
- **Root Cause**: Cluster resources manually modified directly via `kubectl` (drift), or Git repository webhook notification failed.
- **Diagnosis**:
  ```bash
  argocd app get <app_name>
  ```
  Inspect `Diff` section showing differences between Git and Live cluster state.
- **Fix**: Enable automated self-healing in ArgoCD application spec:
  ```yaml
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
  ```

---

## Frequently Asked Questions

### Q1: What is the difference between Continuous Delivery and Continuous Deployment?
**Answer**: In **Continuous Delivery**, code changes are automatically built, tested, scanned, and deployed to staging environments, but deployment to production requires a **manual human approval gate**. In **Continuous Deployment**, every code change that passes the automated pipeline is deployed to production automatically with **zero human intervention**.

### Q2: What is the difference between Blue/Green Deployments and Canary Deployments?
**Answer**: **Blue/Green Deployment** maintains two complete identical physical environments (Blue = Active, Green = Idle). Traffic is switched 100% instantly at the router level. **Canary Deployment** progressively shifts a small percentage of real user traffic (e.g. 5% -> 25% -> 100%) to a small subset of new version instances, monitoring health metrics prior to full promotion.

---

## Interview Questions

### Beginner Questions

#### Q1: What is Continuous Integration (CI)?
- **Difficulty**: Beginner
- **Expected Answer**: Continuous Integration is the engineering practice of frequently merging developer code changes into a central repository multiple times per day. Every merge triggers automated build, linting, and unit test pipelines to catch integration bugs early.
- **Detailed Explanation**:
  Without CI, developers work on isolated long-lived feature branches, leading to "Merge Hell" when attempting to combine code weeks later. CI enforces small, frequent commits validated by automated build servers.
- **Why Interviewer Asked This**: Core DevOps methodology question.
- **Common Wrong Answer**: *"CI is deploying code directly to production servers automatically."*
- **Best Answer**: Explain CI as frequent code merging + automated build/testing.
- **Production Example**: Running GitHub Actions workflows on every pull request to execute `npm test`.
- **Follow-up Questions**:
  - What are the primary benefits of Shift-Left testing in CI?

---

#### Q2: What is a Jenkinsfile and what is the difference between Declarative and Scripted syntax?
- **Difficulty**: Beginner
- **Expected Answer**: A `Jenkinsfile` is a text file storing the pipeline-as-code definition for Jenkins. **Declarative** syntax uses a structured, rigid schema (`pipeline { agent; stages; stage; steps }`) designed for ease of use and readability. **Scripted** syntax uses raw Groovy code (`node { stage { ... } }`) providing unlimited procedural control at the expense of complexity.
- **Detailed Explanation**:
  Declarative pipelines are the modern standard recommended by Jenkins because they provide built-in error checking, syntax validation, and clean stage execution flows.
- **Why Interviewer Asked This**: Evaluates Jenkins pipeline-as-code competence.
- **Common Wrong Answer**: *"Scripted pipelines are newer and replace Declarative pipelines."*
- **Best Answer**: Differentiate structured YAML-like Declarative syntax vs programmatic Groovy Scripted syntax.
- **Production Example**: Writing a Declarative `Jenkinsfile` stored in the root of an application Git repository.
- **Follow-up Questions**:
  - How do you import reusable functions into a Jenkinsfile using Shared Libraries?

---

### Intermediate Questions

#### Q3: What is GitOps, and why is it superior to traditional Push-based CI/CD for Kubernetes?
- **Difficulty**: Intermediate
- **Expected Answer**: GitOps is an operational framework where Git is the Single Source of Truth for infrastructure and application state. A pull-based controller (ArgoCD) running inside the cluster continuously synchronizes the live cluster state with Git.
- **Detailed Explanation**:
  Advantages over Push-based CI/CD:
  1. **Security**: Production cluster credentials never leave the cluster; CI runners do not need cluster admin access.
  2. **Drift Detection & Self-Healing**: If someone manually edits a pod via `kubectl`, GitOps controllers automatically overwrite the manual change to match Git.
  3. **Instant Audit & Rollback**: Rolling back production is as simple as running `git revert` in Git.
- **Why Interviewer Asked This**: Modern cloud-native delivery architecture question.
- **Common Wrong Answer**: *"GitOps means using Git commands inside a Bash script."*
- **Best Answer**: Explain Git as single source of truth + pull-based in-cluster reconciliation loops (ArgoCD).
- **Production Example**: Managing multi-cluster Kubernetes deployments via ArgoCD Applications.
- **Follow-up Questions**:
  - How does ArgoCD handle sensitive secrets in GitOps repositories?

---

### Advanced Questions

#### Q4: Explain how to design a zero-downtime Canary deployment pipeline with automated Prometheus metric rollback.
- **Difficulty**: Advanced
- **Expected Answer**: Use Argo Rollouts or Flagger combined with Prometheus metrics to execute progressive traffic shifting and automated rollback.
- **Detailed Explanation**:
  1. **Deploy Canary**: Argo Rollouts creates a new version 2 pod and sets Canary traffic split to 10% via NGINX Ingress / AWS ALB.
  2. **Analysis Template**: Argo Rollouts executes a Prometheus query every 1 minute during a 10-minute analysis window:
     ```promql
     sum(rate(http_requests_total{status=~"5..",app="api"}[2m])) 
     / 
     sum(rate(http_requests_total{app="api"}[2m]))
     ```
  3. **Evaluation**:
     - If HTTP 5xx error rate < 0.5% and latency p95 < 200ms: Step-increase traffic (10% -> 30% -> 60% -> 100%).
     - If error rate > 0.5%: Abort rollout instantly, route 100% traffic back to v1, and scale v2 replicas to 0.
- **Why Interviewer Asked This**: Senior SRE progressive delivery design evaluation.
- **Common Wrong Answer**: *"Manually watch logs in Grafana for 10 minutes and press stop if it looks bad."*
- **Best Answer**: Detail Argo Rollouts / Flagger, PromQL error-rate queries, traffic-splitting routers, and automated metric abort triggers.
- **Production Example**: Automated Canary analysis using Argo Rollouts and Prometheus metrics.
- **Follow-up Questions**:
  - What is the difference between ArgoCD and Argo Rollouts?

---

### Scenario-Based Questions

#### Q5: Scenario: A critical security patch must be deployed to 50 microservices immediately. The standard CI pipeline takes 20 minutes per service due to slow integration tests. How do you bypass bottleneck stages safely to emergency-deploy the patch?
- **Difficulty**: Scenario-Based
- **Expected Answer**: Implement a emergency fast-track pipeline workflow using conditional Git commit flags or dedicated hotfix pipelines while maintaining mandatory security scans.
- **Detailed Explanation**:
  1. **DO NOT skip security scans**: Emergency deployments must still execute Trivy container scans and secret checks.
  2. **Bypass non-critical slow stages**: Use commit message flags (e.g. `[skip integration-tests]`) evaluated in pipeline conditionals:
     ```yaml
     if: "!contains(github.event.head_commit.message, '[skip integration-tests]')"
     ```
  3. **Parallelize Pipeline Execution**: Run build, scan, and staging deployments in parallel using matrix strategies.
  4. **Post-Deployment Verification**: Run the skipped integration tests asynchronously in staging after emergency prod release to verify no regressions occurred.
- **Why Interviewer Asked This**: Evaluates risk management, pipeline mechanics, and incident response balance.
- **Common Wrong Answer**: *"Manually SSH into all 50 servers and copy-paste the new code."* (High error risk, breaks version control).
- **Best Answer**: Explain pipeline conditional skipping for slow test suites while retaining mandatory security scans and async post-verify testing.
- **Production Example**: Emergency hotfix pipeline execution with `[hotfix]` commit tag handling.
- **Follow-up Questions**:
  - How do you prevent developers from abusing `[skip tests]` flags in non-emergency situations?

---

## HR Perspective

### How Interview Panels Evaluate DevOps Candidates on CI/CD

```text
+-----------------------------------------------------------------------+
|                     CI/CD EVALUATION SCORECARD                        |
+-----------------------------------------------------------------------+
| 1. Pipeline Architecture & Platform Syntax (35%)                      |
|    - GitHub Actions, Jenkinsfile, GitLab CI, BuildKit caching          |
+-----------------------------------------------------------------------+
| 2. Deployment Strategies & DevSecOps (40%)                            |
|    - Blue/Green, Canary, GitOps (ArgoCD), Trivy, SonarQube, Gitleaks  |
+-----------------------------------------------------------------------+
| 3. Outage Triage & Rollback Automation (25%)                          |
|    - Failed rollouts, atomic Helm upgrades, cache misses, OIDC auth   |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

### Essential CI/CD Tool Command Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Task / Goal         | Command / Syntax                                                |
+---------------------+-----------------------------------------------------------------+
| GitHub Actions Runs | gh run list \| gh run watch <run_id>                            |
| Manual Workflow Run | gh workflow run <file.yml> -f env=prod                          |
| ArgoCD App Sync     | argocd app sync <app_name>                                      |
| ArgoCD Rollback     | argocd app rollback <app_name> <revision>                       |
| Atomic Helm Upgrade | helm upgrade --install <release> <chart> --wait --atomic        |
| Secret Leak Scan    | gitleaks detect --source . -v                                   |
| Trivy Image Scan    | trivy image --exit-code 1 --severity HIGH,CRITICAL <image>     |
| Docker Buildx Cache | docker buildx build --cache-from type=gha --cache-to type=gha   |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Pipeline Platform | Primary Configuration File | Syntax Type | Secret Storage Mechanism |
| :--- | :--- | :--- | :--- |
| **GitHub Actions** | `.github/workflows/*.yml` | Declarative YAML | GitHub Encrypted Secrets (`${{ secrets.SECRET }}`) |
| **Jenkins** | `Jenkinsfile` | Declarative / Scripted Groovy | Jenkins Credentials Store (`credentialsId`) |
| **GitLab CI** | `.gitlab-ci.yml` | Declarative YAML | GitLab CI/CD Variables (`$CI_VARIABLE`) |
| **ArgoCD** | `application.yaml` | Kubernetes Custom Resource (CRD) | HashiCorp Vault / SealedSecrets |

---

## Summary

This masterclass has provided complete coverage of Continuous Integration, Continuous Delivery, progressive deployment strategies (Blue/Green, Canary), GitHub Actions, Jenkins Declarative Pipelines, GitLab CI, DevSecOps security automation (`Trivy`, `Gitleaks`, `SonarQube`), and pull-based GitOps continuous delivery using ArgoCD.

Proceed next to `10-Monitoring.md` to master Prometheus metrics, PromQL queries, Grafana dashboards, Alertmanager routing, and Observability architecture.

---

## Additional Resources

- **GitHub Actions Documentation**: [docs.github.com/actions](https://docs.github.com/actions)
- **ArgoCD GitOps Documentation**: [argo-cd.readthedocs.io](https://argo-cd.readthedocs.io)
- **Jenkins Pipeline User Guide**: [jenkins.io/doc/book/pipeline](https://jenkins.io/doc/book/pipeline)

---

*(End of 09-CI-CD.md)*
