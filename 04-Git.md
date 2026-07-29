# Advanced Git, Branching Strategies, Reflog & GitOps Masterclass (0–3 YOE)

---

## About This Guide

This guide is an enterprise-grade masterclass on version control systems, Git internal architecture, branching strategies, interactive rebasing, history manipulation, GitOps workflows, and production incident recovery.

Designed specifically for candidates with 0–3 years of experience preparing for DevOps, Site Reliability Engineering (SRE), Cloud, and Platform Engineering interviews, this module covers the mechanics of `.git` objects, tree manipulation, merge resolution, rebase safety, branch protection, pre-commit security hooks, and GitOps automation with ArgoCD. Every concept is accompanied by deep technical mechanics, ASCII/Mermaid Git graphs, copy-paste executable terminal commands, production configuration files, hands-on lab exercises, and detailed interview question solutions.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Understand Git Internals**: Master the internal structure of `.git` (Blobs, Trees, Commits, Annotated Tags, and `HEAD` pointers) and SHA-1/SHA-256 object hashing mechanics.
- **Master Branching & Merging**: Perform Fast-Forward merges, 3-Way merges, interactive rebasing (`git rebase -i`), squashing, cherry-picking, and systematic merge conflict resolution.
- **Recover Lost Commits & History**: Use `git reflog`, `git fsck`, `git reset` (soft, mixed, hard), and `git revert` to recover deleted branches, accidentally uncommitted files, and corrupted repositories.
- **Implement Enterprise Delivery Workflows**: Compare Gitflow, GitHub Flow, and Trunk-Based Development models; enforce branch protection rules and automated pull request (PR) gating.
- **Automate DevSecOps & GitOps**: Prevent secret leakage using pre-commit hooks and Git LFS, and implement declarative continuous delivery using ArgoCD and FluxCD.
- **Ace Technical & Scenario Interviews**: Answer 120+ structured interview questions across Beginner, Intermediate, Advanced, and Scenario categories with senior-level confidence.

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

Git is the fundamental version control system underpinning all modern software engineering, Infrastructure as Code (IaC), CI/CD pipelines, and GitOps delivery frameworks.

```text
+-----------------------------------------------------------------------+
|                        THE DEVOPS GIT ECOSYSTEM                       |
+-----------------------------------------------------------------------+
| Version Control      | Git CLI, GitHub, GitLab, Bitbucket             |
+----------------------+------------------------------------------------+
| Infrastructure as Code| Terraform HCL, Ansible Playbooks, CloudFormation|
+----------------------+------------------------------------------------+
| CI/CD Pipelines      | GitHub Actions, GitLab CI, Jenkins, Tekton    |
+----------------------+------------------------------------------------+
| GitOps Controllers   | ArgoCD, FluxCD, Atlantis (IaC Pull Requests)   |
+-----------------------------------------------------------------------+
```

In a cloud-native DevOps environment, **Git is the Single Source of Truth**. Infrastructure is defined as code in Git. Kubernetes application manifests are stored in Git. Pipeline changes are proposed via Git pull requests. Understanding Git beyond basic `push` and `pull` commands—mastering history manipulation, reflog recovery, and branching hygiene—is a core requirement for every DevOps engineer.

---

## Concepts

### 1. Centralized vs. Distributed Version Control

- **Centralized Version Control Systems (CVCS)** (e.g. SVN, Perforce): Single central server holds the complete revision history. Developers check out single file snapshots locally. If the central server goes down, development halts and historical operations are blocked.
- **Distributed Version Control Systems (DVCS)** (e.g. Git, Mercurial): Every developer's local machine contains a full clone of the entire repository object database and complete commit history. Developers commit, branch, and inspect history offline with zero network dependency.

```text
CENTRALIZED (SVN)                          DISTRIBUTED (GIT)
+---------------+                          +---------------+        +---------------+
| Central Server|                          | Developer A   | <----> | Developer B   |
| (Full History)|                          | (Full History)|        | (Full History)|
+-------┬-------+                          +-------┬-------+        +-------┬-------+
        │                                          │                        │
  +-----+-----+                                    +----------+-------------+
  │           │                                               │
  ▼           ▼                                               ▼
[Dev A]    [Dev B]                                   +---------------+
(Single)   (Single)                                  | Remote (Origin)|
                                                     | (Full History)|
                                                     +---------------+
```

---

### 2. The 3 Trees of Git & `HEAD` Pointer

Git tracks code state across three distinct local logical zones:

```text
+---------------------+      git add       +---------------------+     git commit     +---------------------+
| Working Directory   | ─────────────────> | Staging Area        | ─────────────────> | Commit Database     |
| (Local Modified)    | <───────────────── | (Index File)        | <───────────────── | (.git Object Store) |
+---------------------+    git restore     +---------------------+    git reset/checkout +---------------------+
```

1. **Working Directory (Working Tree)**: The physical files on your local disk currently being edited.
2. **Staging Area (Index)**: A single binary file (`.git/index`) staging the exact changeset snapshot prepared for the next commit.
3. **Commit History (Repository Database)**: Immutable snapshot graph stored inside `.git/objects/`.
4. **`HEAD` Pointer**: A reference file (`.git/HEAD`) pointing to the currently checked-out branch or commit. If `HEAD` points directly to a commit hash rather than a branch reference, Git is in a **Detached HEAD** state.

---

## Deep Explanation

### 1. Git Internal Object Architecture (`.git/objects`)

Git stores all data as Key-Value pairs inside `.git/objects/`, where the Key is a 40-character SHA-1 (or 64-character SHA-256) hash of the object content, and the Value is zlib-compressed data.

```text
                        +----------------------+
                        | Commit Object        |
                        | Tree: a1b2c3d        |
                        | Parent: f9e8d7c      |
                        | Author: Alice        |
                        +----------┬-----------+
                                   │
                                   ▼
                        +----------------------+
                        | Tree Object (Root /) |
                        | 100644 blob -> f1e2  | (main.py)
                        | 040000 tree -> c3d4  | (src/)
                        +----------┬-----------+
                                   │
        +--------------------------+--------------------------+
        │                                                     │
        ▼                                                     ▼
+-----------------------+                             +-----------------------+
| Blob Object           |                             | Tree Object (src/)    |
| (raw file content of  |                             | 100644 blob -> e5f6   | (app.py)
|  main.py)             |                             +-----------------------+
+-----------------------+
```

- **Blob (Binary Large Object)**: Stores raw file content only. Filenames, permissions, and creation dates are NOT stored in blobs.
- **Tree Object**: Represents a directory. Maps directory structure, filenames, file mode permissions (e.g. `100644`, `100755`), and points to underlying Blobs or sub-Trees.
- **Commit Object**: Stores top-level Tree hash, parent commit hash(es), author, committer, timestamp, and commit message.
- **Annotated Tag Object**: Points to a commit object with cryptographic GPG signature, tagger identity, and tag description.

---

### 2. Merge Strategies & Rebase Mechanics

#### Fast-Forward Merge vs. 3-Way Merge

```text
FAST-FORWARD MERGE (Linear History)
Before:  A --- B (main)
                \
                 C --- D (feature)
After:   A --- B --- C --- D (main)

3-WAY MERGE (Non-Linear History with Merge Commit)
Before:  A --- B --- E (main)
                \
                 C --- D (feature)
After:   A --- B --- E ------- M (Merge Commit on main)
                \             /
                 C --- D -----+
```

- **Fast-Forward Merge**: If no new commits were added to `main` since `feature` branched off, Git simply moves the `main` pointer forward to point to the latest `feature` commit without creating a merge commit.
- **3-Way Merge**: If `main` has progressed with new commits while `feature` was developed, Git identifies 3 snapshots: Common Ancestor (`B`), Target Branch Tip (`E`), and Source Branch Tip (`D`), generating a new **Merge Commit (`M`)** with two parent pointers.

#### Interactive Rebasing (`git rebase -i`)

Rebasing rewrites commit history by taking commits from a feature branch and replaying them one by one on top of another base branch tip:

```text
REBASE MECHANICS (Linear History Alignment)
Before:  A --- B --- E (main)
                \
                 C --- D (feature)

After:   A --- B --- E (main)
                      \
                       C' --- D' (feature)
```

> [!WARNING]
> **Golden Rule of Rebasing**: **Never rebase commits that have already been pushed to a public or shared remote repository!** Rebasing changes commit SHA hashes, creating duplicate divergent history for team members.

---

## Architecture

### Enterprise GitOps Delivery Architecture (ArgoCD & Kubernetes)

```text
                                +---------------------------+
                                | Developer Workspace       |
                                | git commit & git push     |
                                +-------------┬-------------+
                                              │
                                              ▼
+-----------------------------------------------------------------------------------+
| Git Remote Repository (GitHub / GitLab)                                           |
| - Repository 1: Application Source Code                                           |
| - Repository 2: Kubernetes Manifests (GitOps Repository - Single Source of Truth) |
+---------------------------------------------┬-------------------------------------+
                                              │ Webhook Trigger
                                              ▼
+-----------------------------------------------------------------------------------+
| CI Pipeline (GitHub Actions)                                                      |
| 1. Run Unit Tests & Linting                                                       |
| 2. Build Multi-Stage Docker Image                                                 |
| 3. Scan Image with Trivy                                                          |
| 4. Push Image to Container Registry (ECR)                                         |
| 5. Update Image Tag in GitOps Repository via Pull Request                         |
+---------------------------------------------┬-------------------------------------+
                                              │
                                              ▼
+-----------------------------------------------------------------------------------+
| Kubernetes Production Cluster                                                     |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  | ArgoCD GitOps Controller (Running in Cluster)                              |  |
|  | - Continuously monitors GitOps Repository in Git                           |  |
|  | - Compares Desired State (Git) vs Live State (Kubernetes Cluster)           |  |
|  | - Automatically applies sync changes to cluster when PR merges           |  |
|  +--------------------------------------┬--------------------------------------+  |
|                                         │                                         |
|                                         ▼                                         |
|  [ K8s Deployment ] ──> [ Pod v1.2.0 ] ──> [ Service ] ──> [ Ingress ]            |
+-----------------------------------------------------------------------------------+
```

---

## Workflow

### 1. Trunk-Based Development Workflow (Modern DevOps Standard)

```text
                  +-----------------------------------+
                  | Main Branch (Always Production-Ready)|
                  +----------------─┬-----------------+
                                    │ Short-Lived Feature Branch (< 24 Hours)
                                    ▼
                         +--------------------+
                         | feature/add-metric |
                         | 1-2 small commits  |
                         +----------┬---------+
                                    │ Pull Request & Automated CI Pass
                                    ▼
                  +-----------------------------------+
                  | Merge to Main (Automated Deploy)  |
                  +-----------------------------------+
```

---

## Diagrams

### Gitflow vs. Trunk-Based Development Comparison

```mermaid
graph TD
    subgraph Gitflow Model - High Overhead
        GF_Main[main branch - Production Releases]
        GF_Develop[develop branch - Integration]
        GF_Feature[feature branches - Weeks long]
        GF_Release[release branches - Hardening]
        GF_Hotfix[hotfix branches - Emergency]
        
        GF_Feature -->|Merge| GF_Develop
        GF_Develop -->|Cut| GF_Release
        GF_Release -->|Merge| GF_Main
        GF_Hotfix -->|Merge| GF_Main
    end

    subgraph Trunk-Based Model - Modern DevOps Standard
        TB_Main[main branch - Continuous Deployment]
        TB_Short1[short-lived branch < 1 day]
        TB_Short2[short-lived branch < 1 day]
        
        TB_Short1 -->|PR + Automated CI| TB_Main
        TB_Short2 -->|PR + Automated CI| TB_Main
    end
```

---

## Real World Examples

### Real-World Example 1: Recovering an Accidentally Deleted Production Branch via Reflog

**Scenario**: A DevOps engineer accidentally executed `git branch -D release/v2.4.0` locally and pushed a deletion to remote `git push origin --delete release/v2.4.0`. The release branch contained 15 unmerged hotfix commits.

**Root Cause Analysis**:
1. Branch pointers in Git are simple 41-byte text files (`.git/refs/heads/branch_name`) containing a 40-character commit SHA. Deleting a branch deletes the pointer file, NOT the underlying commit objects.
2. The commit objects remain intact in `.git/objects/` until garbage collection runs (`git gc`).
3. Running `git reflog` inspects the local Reference Log tracking every change to `HEAD`.

**Resolution Steps**:
1. Run `git reflog` to locate the exact commit SHA before deletion:
   ```bash
   git reflog
   # Output: e7a910f HEAD@{2}: commit: fix: resolve memory leak in worker
   ```
2. Recreate the deleted branch pointing to that commit SHA:
   ```bash
   git checkout -b release/v2.4.0 e7a910f
   ```
3. Push the restored branch back to remote:
   ```bash
   git push origin release/v2.4.0
   ```

---

### Real-World Example 2: Resolving a Complex 3-Way Merge Conflict in a Terraform Repo

**Scenario**: Two DevOps engineers simultaneously modified `terraform/main.tf` on separate branches (`feature/vpc-subnet` and `main`). Attempting `git merge feature/vpc-subnet` outputs:
`CONFLICT (content): Merge conflict in terraform/main.tf. Automatic merge failed; fix conflicts and then commit the result.`

**Resolution Steps**:
1. Open `terraform/main.tf` and locate conflict markers:
   ```hcl
   <<<<<<< HEAD
   resource "aws_vpc" "main" {
     cidr_block = "10.0.0.0/16"
     enable_dns_hostnames = true
   }
   =======
   resource "aws_vpc" "main" {
     cidr_block = "10.0.0.0/16"
     enable_dns_support   = true
     enable_dns_hostnames = true
   }
   >>>>>>> feature/vpc-subnet
   ```
2. Manually edit file to combine intended updates, removing markers:
   ```hcl
   resource "aws_vpc" "main" {
     cidr_block           = "10.0.0.0/16"
     enable_dns_support   = true
     enable_dns_hostnames = true
   }
   ```
3. Stage resolved file and commit:
   ```bash
   git add terraform/main.tf
   git commit -m "fix: resolve merge conflict in VPC resource block"
   ```

---

## Production Examples

### 1. Enterprise Pre-Commit Secret Scanner Configuration (`.pre-commit-config.yaml`)

```yaml
# ==============================================================================
# Enterprise Git Pre-Commit Hook Configuration
# Path: .pre-commit-config.yaml
# Install via: pip install pre-commit && pre-commit install
# ==============================================================================

repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-json
      - id: check-added-large-files
        args: ['--maxkb=500']
      - id: detect-private-key

  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.1
    hooks:
      - id: gitleaks

  - repo: https://github.com/hashicorp/terraform-schema
    rev: v1.5.0
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
```

---

### 2. Enterprise Master `.gitignore` Configuration Template

```text
# ==============================================================================
# Master Production .gitignore Template for DevOps & Cloud Projects
# Path: .gitignore
# ==============================================================================

# OS System Files
.DS_Store
Thumbs.db
*~
*.swp

# Terraform Files & Local State (CRITICAL: Never commit state to Git)
*.tfstate
*.tfstate.backup
*.tfvars
.terraform/
.terraform.lock.hcl.tmp

# Kubernetes & Helm Artifacts
*.kubeconfig
kubeconfig
helm-values-local.yaml

# Credentials, Keys & Local Envs
*.pem
*.key
*.crt
*.pfx
.env
.env.local
secrets.yaml
aws_credentials

# Node.js & Python Dependencies
node_modules/
__pycache__/
*.pyc
venv/
.venv/

# Build Output Directories
dist/
build/
*.tar.gz
*.zip
```

---

## Commands

### Categorized Git Command Reference (50+ Commands)

#### Category A: Core Operations & Repository Setup
```bash
# 1. Initialize a new local Git repository with main branch
git init -b main

# 2. Clone a remote repository over SSH
git clone git@github.com:organization/repository.git

# 3. Clone repository with depth 1 (Shallow clone for fast CI builds)
git clone --depth 1 git@github.com:organization/repository.git

# 4. Inspect status of working directory and staging area
git status

# 5. Add specific file to staging area
git add terraform/main.tf

# 6. Add all modified and new files to staging area
git add .

# 7. Commit staged files with inline commit message
git commit -m "feat: add AWS S3 bucket module"

# 8. Amend previous commit message without changing code
git commit --amend -m "feat: add AWS S3 bucket module with encryption"

# 9. Amend previous commit adding newly staged files
git commit --amend --no-edit
```

#### Category B: History, Logs & Inspections
```bash
# 10. View commit log in concise single-line format
git log --oneline -n 10

# 11. View commit history with graphical branch topology
git log --oneline --graph --all --decorate

# 12. View commit history showing file change statistics
git log --stat -n 5

# 13. Search commit history for specific text change ("pickaxe" search)
git log -S "AWS_ACCESS_KEY_ID"

# 14. View changes between working directory and staging area
git diff

# 15. View changes between staging area and last commit
git diff --staged

# 16. Inspect specific commit details and code diff
git show e7a910f

# 17. View history of every HEAD modification (Reflog)
git reflog
```

#### Category C: Branching, Switching & Merging
```bash
# 18. List all local branches
git branch

# 19. List all local and remote tracking branches
git branch -a

# 20. Create new branch from current branch
git branch feature/ingress-controller

# 21. Create and switch to new branch immediately
git checkout -b feature/ingress-controller
# or (Modern)
git switch -c feature/ingress-controller

# 22. Delete branch safely (fails if unmerged)
git branch -d feature/ingress-controller

# 23. Force delete branch
git branch -D feature/ingress-controller

# 24. Rename current branch
git branch -m feature/old-name feature/new-name

# 25. Merge target branch into current branch creating merge commit
git merge feature/ingress-controller --no-ff

# 26. Abort an in-progress merge conflict
git merge --abort
```

#### Category D: Rebasing, Cherry-Picking & Stashing
```bash
# 27. Rebase current branch on top of main branch
git rebase main

# 28. Interactive rebase last 4 commits (squash, edit, drop)
git rebase -i HEAD~4

# 29. Abort an in-progress rebase operation
git rebase --abort

# 30. Continue rebase after resolving conflict
git rebase --continue

# 31. Apply specific commit from another branch to current branch
git cherry-pick e7a910f

# 32. Save modified uncommitted changes to temporary stash
git stash push -m "WIP: database migration work"

# 33. List all saved stashes
git stash list

# 34. Apply latest stash and remove it from stash list
git stash pop

# 35. Apply specific stash without removing it
git stash apply stash@{1}

# 36. Clear all saved stashes
git stash clear
```

#### Category E: Undoing Changes & History Recovery
```bash
# 37. Discard modifications in working tree for specific file
git restore terraform/main.tf

# 38. Unstage file moving changes back to working tree
git restore --staged terraform/main.tf

# 39. Soft reset: Undo last commit, keep changes staged
git reset --soft HEAD~1

# 40. Mixed reset (Default): Undo last commit, keep changes in working directory
git reset --mixed HEAD~1

# 41. Hard reset: DISCARD last commit and ALL uncommitted local changes
git reset --hard HEAD~1

# 42. Create new inverse commit reverting changes introduced by commit e7a910f
git revert e7a910f

# 43. Clean untracked files recursively from working tree
git clean -fd
```

#### Category F: Remote Repositories & Advanced Tools
```bash
# 44. Display remote repository URLs
git remote -v

# 45. Add upstream remote for cloned forks
git remote add upstream git@github.com:original/repository.git

# 46. Fetch all branches and tags from remote without merging
git fetch --all --prune

# 47. Pull remote changes (Fetch + Merge)
git pull origin main

# 48. Pull remote changes with rebase instead of merge
git pull --rebase origin main

# 49. Force push updated rebased branch (Safe version)
git push origin feature/api --force-with-lease

# 50. Binary search commit history to find commit introducing a bug
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
```

---

## Configuration Examples

### Global Hardened Git Configuration (`~/.gitconfig`)

```ini
# ==============================================================================
# Global Git User Configuration & Production Aliases
# Path: ~/.gitconfig
# ==============================================================================

[user]
    name = DevOps Engineer
    email = devops@example.com
    signingkey = 3AA5C34371567BD2

[commit]
    gpgsign = true

[core]
    editor = vim
    autocrlf = input
    whitespace = error-all
    excludesfile = ~/.gitignore_global

[pull]
    rebase = true

[fetch]
    prune = true

[alias]
    st = status -sb
    co = checkout
    sw = switch
    br = branch
    lg = log --oneline --graph --all --decorate
    last = log -1 HEAD --stat
    unstage = restore --staged
```

---

## Hands-on Labs

### Lab 4.1: Interactive Rebasing, Squashing Micro-Commits & Resolving Merge Conflicts

#### Objective
Create a feature branch with multiple messy commits, perform an interactive rebase to squash commits cleanly into one feat commit, and rebase on top of an updated main branch.

#### Prerequisites
- Git CLI installed.

#### Estimated Time
- 20 Minutes

#### Steps

1. Create a local workspace repository:
   ```bash
   mkdir -p ~/lab_git_rebase && cd ~/lab_git_rebase
   git init -b main
   echo "# System Config" > config.txt
   git add config.txt && git commit -m "initial commit"
   ```

2. Create feature branch and add 3 micro-commits:
   ```bash
   git checkout -b feature/database
   echo "db_host=localhost" >> config.txt
   git commit -am "wip: add host"
   echo "db_port=5432" >> config.txt
   git commit -am "fix typo port"
   echo "db_user=admin" >> config.txt
   git commit -am "add user"
   git log --oneline
   ```

3. Perform interactive rebase to squash last 3 commits into 1:
   ```bash
   git rebase -i HEAD~3
   ```
   In the editor, set the first commit to `pick` and the subsequent two to `squash` (or `s`):
   ```text
   pick a1b2c3d wip: add host
   squash e4f5g6h fix typo port
   squash i7j8k9l add user
   ```
   Save and set final commit message: `feat: configure database connection parameters`.

4. Simulate concurrent update on `main`:
   ```bash
   git checkout main
   echo "app_env=production" >> config.txt
   git commit -am "feat: add app environment variable"
   ```

5. Rebase feature branch on top of main:
   ```bash
   git checkout feature/database
   git rebase main
   ```

6. Resolve conflict in `config.txt`, stage, and complete rebase:
   ```bash
   # Edit config.txt to include all parameters cleanly
   git add config.txt
   git rebase --continue
   ```

#### Expected Output
```text
Successfully rebased and updated refs/heads/feature/database.
* e9f8a7b (HEAD -> feature/database) feat: configure database connection parameters
* c3b2a1d (main) feat: add app environment variable
* 1a2b3c4 initial commit
```

#### Verification
Run `git log --oneline --graph` to verify a perfectly linear commit history.

#### Cleanup
```bash
rm -rf ~/lab_git_rebase
```

---

## Common Mistakes

Here are the top 5 Git mistakes made by junior DevOps candidates:

1. **Hardcoding AWS Keys or Passwords in Git Repositories**: Once a secret is committed, it remains stored permanently in `.git/objects` history even if deleted in a subsequent commit.
2. **Using `git push --force` on Shared Team Branches**: `--force` overwrites remote branch history indiscriminately, erasing commits pushed by team members. Always use `git push --force-with-lease`.
3. **Committing Build Artifacts & `node_modules`**: Bloats repository size permanently and causes merge friction across environments. Always maintain robust `.gitignore` templates.
4. **Long-Lived Feature Branches**: Keeping feature branches unmerged for weeks leads to massive "Merge Hell" conflicts. Adopt short-lived branches (< 24 hours).
5. **Rebasing Public Shared Branches**: Rewriting history on `main` causes duplicate divergent commits for every team member.

---

## Best Practices

1. **Enforce Signed Commits with GPG/SSH**: Cryptographically sign commits (`git commit -S`) to verify author identity and prevent identity spoofing.
2. **Write Structured Conventional Commits**: Format commit messages as `type(scope): description` (e.g. `feat(vpc): add public subnets`, `fix(k8s): update memory limits`).
3. **Automate Pre-Commit Scanning**: Use `gitleaks` and `pre-commit` hooks locally to catch hardcoded secrets before they enter Git staging.
4. **Use Shallow Clones in CI/CD**: Run `git clone --depth 1` in automated deployment pipelines to save bandwidth and speed up build executions.
5. **Maintain Clean Branching Hygiene**: Delete feature branches immediately after PR merge (`git push origin --delete feature-branch`).

---

## Troubleshooting Guide

### 1. Problem: Accidentally Committed a Secret API Key (`AWS_SECRET_ACCESS_KEY`)

- **Symptoms**: Secret scanner or GitHub secret protection blocks push: `CRITICAL: AWS Access Key detected in commit`.
- **Root Cause**: Sensitive secret committed to Git history.
- **Diagnosis**: Identify exact commit containing secret via `git log -S "AKIA..."`.
- **Fix**:
  1. Revoke the secret immediately in AWS IAM console! (Rule 1 of security breaches).
  2. Purge file from all Git history using `git-filter-repo` tool:
     ```bash
     pip install git-filter-repo
     git filter-repo --invert-paths --path terraform/terraform.tfvars
     ```
  3. Force push updated sanitized repository:
     ```bash
     git push origin --force --all
     ```
- **Prevention**: Use `.gitignore` and `gitleaks` pre-commit hooks.

---

### 2. Problem: Detached HEAD State

- **Symptoms**: Git outputs `You are in 'detached HEAD' state. You can look around, make experimental changes and commit them...`.
- **Root Cause**: You checked out a specific commit hash (`git checkout e7a910f`) or tag directly instead of a branch name.
- **Fix**:
  - If changes were made that you want to keep:
    ```bash
    git switch -c feature/saved-work
    ```
  - If no changes were made:
    ```bash
    git checkout main
    ```

---

## Frequently Asked Questions

### Q1: What is the difference between `git merge` and `git rebase`?
**Answer**: `git merge` preserves complete historical context, combining branches by creating a new merge commit with two parent pointers (non-linear history). `git rebase` rewrites history by replaying feature commits one by one on top of the target branch tip, creating a clean, linear history.

### Q2: What is the difference between `git reset --soft`, `--mixed`, and `--hard`?
**Answer**:
- `--soft`: Moves `HEAD` pointer to specified commit; leaves changes staged in Staging Area.
- `--mixed` (Default): Moves `HEAD` pointer; unstages changes into Working Directory.
- `--hard`: Moves `HEAD` pointer and **discards all modifications** in both Staging Area and Working Directory permanently.

---

## Interview Questions

### Beginner Questions

#### Q1: What is the difference between `git pull` and `git fetch`?
- **Difficulty**: Beginner
- **Expected Answer**: `git fetch` downloads remote objects and updates remote tracking branches (`origin/main`) without modifying local working directory files. `git pull` performs a `git fetch` followed by a `git merge` (or `git rebase`), updating local files immediately.
- **Detailed Explanation**:
  `git fetch` is safe because it allows developers to inspect remote changes (`git log origin/main`) prior to integrating them. `git pull` automatically merges remote changes into the currently checked-out branch, which may trigger unexpected merge conflicts.
- **Why Interviewer Asked This**: Core Git workflow question.
- **Common Wrong Answer**: *"git fetch is for downloading new branches and git pull is for updating existing code."*
- **Best Answer**: Explain `git pull = git fetch + git merge`.
- **Production Example**: Running `git fetch --all --prune` in CI scripts to clean up stale remote branch references safely.
- **Follow-up Questions**:
  - How do you configure `git pull` to default to rebase mode?

---

#### Q2: What is `.gitignore` and how does it work?
- **Difficulty**: Beginner
- **Expected Answer**: `.gitignore` is a text file containing glob patterns specifying untracked files that Git should intentionally ignore and exclude from staging and commits.
- **Detailed Explanation**:
  Ignored files include build outputs (`dist/`), dependencies (`node_modules/`), local environment settings (`.env`), and system files (`.DS_Store`).
  Note: If a file was already committed to Git history prior to adding it to `.gitignore`, Git will continue tracking it. It must be untracked using `git rm --cached <file>`.
- **Why Interviewer Asked This**: Evaluates basic repository security and hygiene awareness.
- **Common Wrong Answer**: *"Adding a committed file to .gitignore automatically deletes it from Git history."*
- **Best Answer**: Explain pattern matching syntax and clarify how to untrack previously committed files using `git rm --cached`.
- **Production Example**: Excluding Terraform `.tfstate` files from Git to prevent secret exposure.
- **Follow-up Questions**:
  - How do you ignore a file globally across all local repositories?

---

### Intermediate Questions

#### Q3: What is `git reflog` and how is it used to recover lost work?
- **Difficulty**: Intermediate
- **Expected Answer**: `git reflog` (Reference Log) records every local modification of `HEAD` pointers across all branches over the last 90 days. It allows recovery of deleted branches, lost commits, and reset mistakes.
- **Detailed Explanation**:
  Unlike `git log` which traverses commit ancestry, `git reflog` is an ordered chronological log of every action executed locally (`checkout`, `commit`, `rebase`, `reset`).
  Even if a branch is deleted or a hard reset is performed (`git reset --hard`), the commits remain in `.git/objects` and their SHA hashes are visible in `git reflog`. To recover lost commits, locate the SHA in reflog and run `git checkout -b recover-branch <SHA>`.
- **Why Interviewer Asked This**: Tests real-world emergency recovery competence.
- **Common Wrong Answer**: *"Reflog is just another format for git log."*
- **Best Answer**: Explain reflog as the local undo history for HEAD pointer modifications.
- **Production Example**: Recovering an accidentally hard-reset feature branch.
- **Follow-up Questions**:
  - Does `git reflog` sync to remote repositories like GitHub? (Answer: No, reflog is local only).

---

### Advanced Questions

#### Q4: Explain the difference between `git cherry-pick` and `git rebase`.
- **Difficulty**: Advanced
- **Expected Answer**: `git cherry-pick` copies specific individual commits from one branch and applies them to another target branch. `git rebase` takes an entire sequence of commits from a feature branch and replays all of them on top of another base branch tip.
- **Detailed Explanation**:
  Use `cherry-pick` when you need a single bugfix commit from a `release` or `develop` branch without merging the rest of the unready feature code.
  Use `rebase` when updating an entire feature branch to incorporate the latest changes from `main` linearly.
- **Why Interviewer Asked This**: Evaluates advanced history manipulation choices.
- **Common Wrong Answer**: *"Both commands do the exact same thing."*
- **Best Answer**: Distinguish single commit extraction (`cherry-pick`) from full branch baseline realignment (`rebase`).
- **Production Example**: Backporting a critical security patch commit from `main` into a `release/v1.2` support branch.
- **Follow-up Questions**:
  - What happens if a cherry-picked commit causes a merge conflict?

---

### Scenario-Based Questions

#### Q5: Scenario: You accidentally committed a 2GB database dump file (`dump.rdb`) to your local branch, and `git push` failed because file size exceeds GitHub's 100MB limit. How do you fix your branch history without losing your subsequent code commits?
- **Difficulty**: Scenario-Based
- **Expected Answer**: Use interactive rebasing (`git rebase -i`) or `git reset` to edit the commit history and remove the large binary blob prior to pushing.
- **Detailed Explanation**:
  1. Identify commit position containing the 2GB file:
     ```bash
     git log --oneline
     ```
  2. Start interactive rebase preceding that commit:
     ```bash
     git rebase -i HEAD~3
     ```
  3. Mark the commit containing `dump.rdb` as `edit` (or `e`).
  4. Once rebase pauses at that commit, remove the file and amend:
     ```bash
     rm dump.rdb
     git rm dump.rdb
     git commit --amend --no-edit
     ```
  5. Continue rebase:
     ```bash
     git rebase --continue
     ```
- **Why Interviewer Asked This**: Evaluates real-world Git history manipulation skills.
- **Common Wrong Answer**: *"Run rm dump.rdb and commit again."* (Fails: The 2GB blob remains in historical commit object database, still blocking push).
- **Best Answer**: Explain interactive rebase editing to purge the blob from historical objects completely.
- **Production Example**: Using Git LFS (`git-lfs`) for handling large binary datasets.
- **Follow-up Questions**:
  - What tool can purge large files across an entire repository history automatically? (`git-filter-repo`).

---

## HR Perspective

### How Interview Panels Evaluate DevOps Candidates on Git

```text
+-----------------------------------------------------------------------+
|                    GIT EVALUATION SCORECARD METRICS                   |
+-----------------------------------------------------------------------+
| 1. Branching & Merging Mechanics (35%)                                |
|    - Fast-forward vs 3-way merge, rebase safety rules, conflict fix   |
+-----------------------------------------------------------------------+
| 2. History Manipulation & Incident Recovery (40%)                     |
|    - Reflog, git reset types, git revert, git cherry-pick             |
+-----------------------------------------------------------------------+
| 3. DevSecOps & Delivery Automation (25%)                              |
|    - Secret prevention, pre-commit hooks, GitOps principles           |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

### Essential Git Command Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Task / Goal         | Command                                                         |
+---------------------+-----------------------------------------------------------------+
| Graphical History   | git log --oneline --graph --all --decorate                      |
| Undo Commit (Keep)  | git reset --soft HEAD~1                                         |
| Hard History Reset  | git reset --hard HEAD~1                                         |
| Recover Lost Commit | git reflog  ->  git checkout -b <name> <SHA>                    |
| Interactive Rebase  | git rebase -i HEAD~4                                            |
| Safe Force Push     | git push origin <branch> --force-with-lease                     |
| Apply Single Commit | git cherry-pick <SHA>                                           |
| Temporary Stash     | git stash push -m "msg"  ->  git stash pop                      |
| Clean Working Tree  | git clean -fd                                                   |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Action | Primary Command | Effect on Working Directory | Reversible? |
| :--- | :--- | :--- | :--- |
| **Soft Reset** | `git reset --soft HEAD~1` | Keeps changes staged | Yes (`git reflog`) |
| **Hard Reset** | `git reset --hard HEAD~1` | Discards all changes | Yes via Reflog (if committed) |
| **Revert** | `git revert <SHA>` | Creates new inverse commit | Yes (Safe for shared remote) |
| **Amend** | `git commit --amend` | Replaces last commit | Yes (`git reflog`) |
| **Rebase** | `git rebase main` | Replays commits on main tip | Yes (`git rebase --abort`) |

---

## Summary

This masterclass has provided complete coverage of version control concepts, Git internal architecture (`.git` objects), branching strategies, interactive rebasing, history recovery via `reflog`, pre-commit secret security, and GitOps automation.

Proceed next to `05-Docker.md` to master containerization, Dockerfiles, multi-stage builds, and container networking.

---

## Additional Resources

- **Pro Git Book (Free Online)**: [git-scm.com/book](https://git-scm.com/book)
- **ArgoCD Documentation**: [argo-cd.readthedocs.io](https://argo-cd.readthedocs.io)
- **GitHub Branch Protection Documentation**: [docs.github.com](https://docs.github.com)

---

*(End of 04-Git.md)*
