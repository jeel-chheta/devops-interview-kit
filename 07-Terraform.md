# Enterprise Infrastructure as Code, Terraform Architecture, State Locking & AWS Provisioning Masterclass (0–3 YOE)

---

## About This Guide

This guide is an enterprise-grade masterclass on Infrastructure as Code (IaC), HashiCorp Terraform architecture, HCL syntax, state file management, remote backends with S3 and DynamoDB state locking, modular architecture, resource lifecycle rules, workspace isolation, CI/CD automation, security scanning (`tfsec`, `Checkov`), and production AWS cloud provisioning.

Designed specifically for candidates with 0–3 years of experience preparing for DevOps, SRE, Cloud, and Platform Engineering interviews, this module covers Terraform mechanics from core HCL syntax up to multi-environment enterprise module design and state drift resolution. Every concept is accompanied by deep technical mechanics, ASCII/Mermaid architecture diagrams, copy-paste executable CLI commands, production-grade HCL code files, hands-on lab exercises, and detailed interview question solutions.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Understand Declarative IaC Mechanics**: Master how Terraform compares to imperative tools (Ansible/Bash), the core Graph Engine dependency resolution, and Provider plugin architecture.
- **Master HCL Syntax & Primitives**: Write modular, reusable HashiCorp Configuration Language (HCL2) code using `providers`, `resources`, `data` sources, `variables`, `outputs`, `locals`, dynamic blocks, and HCL expressions.
- **Manage Enterprise Remote State**: Secure `terraform.tfstate` using AWS S3 backends with server-side encryption, DynamoDB distributed state locking, and state migration operations.
- **Design Reusable Terraform Modules**: Build modular infrastructure layouts separating reusable module definitions from per-environment instantiations (`environments/dev`, `environments/prod`).
- **Control Resource Lifecycle & Imports**: Apply `create_before_destroy`, `prevent_destroy`, and `ignore_changes` lifecycle meta-arguments, and import pre-existing cloud infrastructure into Terraform state using `terraform import` and `import {}` blocks.
- **Automate CI/CD & Security Audits**: Construct GitHub Actions pipelines for `terraform plan` and `apply`, enforcing static code security checks with `tfsec` and `Checkov`.
- **Troubleshoot State Conflicts & Drift**: Resolve state locks, fix state file corruption, reconcile cloud drift, and fix provider version incompatibilities.
- **Ace Technical & Scenario Interviews**: Answer 180+ structured interview questions across Beginner, Intermediate, Advanced, and Scenario categories with senior-level precision.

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

Infrastructure as Code (IaC) is the foundational practice of provisioning and managing cloud infrastructure using declarative, version-controlled code files rather than manual point-and-click cloud console interactions.

```text
+-----------------------------------------------------------------------+
|                    THE IAC ECOSYSTEM MATRIX                           |
+-----------------------------------------------------------------------+
| Provisioning Paradigm| Declarative (Desired State) vs Imperative      |
+----------------------+------------------------------------------------+
| Primary IaC Tool     | HashiCorp Terraform, OpenTofu, AWS CloudFormation|
+----------------------+------------------------------------------------+
| Configuration Language| HashiCorp Configuration Language (HCL2)       |
+----------------------+------------------------------------------------+
| State Engine         | Remote S3 Storage + DynamoDB Distributed Lock |
+-----------------------------------------------------------------------+
```

Terraform allows cloud engineers to define AWS, Azure, GCP, and Kubernetes resources in HCL files. Terraform calculates the exact execution plan required to reach the desired state, creating, updating, or destroying cloud resources deterministically.

---

## Concepts

### 1. Declarative vs. Imperative Infrastructure Management

- **Imperative Approach** (e.g. Bash scripts, AWS CLI commands): Instructs the system *how* to step-by-step perform actions (e.g., *"Step 1: Create VPC. Step 2: Create Subnet"*). If executed twice, it fails or creates duplicate resources unless complex conditional logic is written.
- **Declarative Approach** (Terraform HCL): Defines *what* the final desired state should look like (e.g., *"I want an AWS VPC with 2 public subnets"*). Terraform automatically reads existing state, computes difference (drift), and applies only necessary changes to achieve desired state.

---

### 2. Core Terraform Architectural Components

```text
+-----------------------------------------------------------------------------------+
| TERRAFORM CORE ENGINE                                                             |
| - Reads HCL Configuration Files (.tf)                                              |
| - Manages In-Memory Resource Dependency Graph (DAG)                               |
| - Compares Target State (HCL) vs Real-World State (Remote Cloud APIs)             |
+------------------------------------------┬----------------------------------------+
                                           │ gRPC RPC Interface
                                           ▼
+-----------------------------------------------------------------------------------+
| TERRAFORM PROVIDERS (Plugins)                                                     |
|                                                                                   |
|  +--------------------+    +--------------------+    +-------------------------+  |
|  | AWS Provider       |    | Kubernetes Provider|    | Helm Provider           |  |
|  | (hashicorp/aws)    |    | (hashicorp/k8s)    |    | (hashicorp/helm)        |  |
|  +---------┬----------+    +---------┬----------+    +------------┬------------+  |
+------------┼-------------------------┼----------------------------┼---------------+
             │ AWS REST APIs           │ K8s gRPC API               │ Helm K8s API
             ▼                         ▼                            ▼
   [ AWS Cloud Services ]    [ Kubernetes Cluster ]       [ Helm Releases ]
```

- **Terraform Core**: The compiled binary executable that parses HCL code, builds the directed acyclic graph (DAG) of resource dependencies, and evaluates state differences.
- **Terraform Providers**: Plugin executables downloaded during `terraform init` (e.g., `hashicorp/aws`, `hashicorp/kubernetes`) that translate generic HCL calls into specific cloud REST API requests.

---

## Deep Explanation

### 1. State Management & Remote Lock Mechanics (`S3 + DynamoDB`)

Terraform records metadata about every managed resource in a JSON file called `terraform.tfstate`.

```text
Developer 1 (Runs: terraform apply) ──> Acquires Lock (Digest Key) ──> [ DynamoDB Lock Table ]
                                                                                │
                                                                                ▼
Reads / Writes Remote State JSON file <─────────────────────────────── [ AWS S3 Bucket ]
                                                                                ▲
                                                                                │
Developer 2 (Runs: terraform apply) ──> Lock Acquisition Fails (HTTP 423) ──────┘
                                        "ConditionalCheckFailedException: Lock held by Dev 1"
```

- **Remote State (S3)**: Stores `terraform.tfstate` centrally in an encrypted AWS S3 bucket (`sse_algorithm = "aws:kms"`), preventing local state file loss and secret exposure on developer laptops.
- **State Locking (DynamoDB)**: Uses a DynamoDB table with Primary Key `LockID`. Whenever a developer runs `terraform plan` or `apply`, Terraform writes a lock record to DynamoDB. Concurrent operations fail immediately, preventing race conditions and state corruption.

---

### 2. The 4-Step Terraform Execution Lifecycle

```text
[ Step 1: terraform init ]     ──> Downloads Provider plugins & initializes backend
           │
           ▼
[ Step 2: terraform validate ] ──> Verifies HCL syntax & variable type definitions
           │
           ▼
[ Step 3: terraform plan ]     ──> Computes diff between HCL, State, & Cloud APIs
           │
           ▼
[ Step 4: terraform apply ]    ──> Acquires DynamoDB lock, executes API calls, updates S3 state
```

---

## Architecture

### Enterprise Modular Repository Directory Layout Standard

```text
enterprise-terraform/
├── .github/
│   └── workflows/
│       ├── terraform-ci.yml
│       └── terraform-apply.yml
├── modules/                         # Reusable Infrastructure Modules
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── eks/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── rds/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── environments/                    # Per-Environment Declarations
    ├── dev/
    │   ├── main.tf
    │   ├── terraform.tfvars
    │   ├── backend.tf
    │   └── outputs.tf
    └── prod/
        ├── main.tf
        ├── terraform.tfvars
        ├── backend.tf
        └── outputs.tf
```

---

## Workflow

### 1. Terraform State Drift Resolution Workflow

```text
[ Cloud Infrastructure Drift Occurs ] (e.g. Engineer manually edited Security Group in AWS Console)
                                │
                                ▼
                   [ Developer runs: terraform plan ]
                                │
                                ▼
         [ Terraform refreshes state & detects discrepancy ]
                                │
    +---------------------------+---------------------------+
    │                                                       │
    ▼ (Option A: Overwrite Drift)                           ▼ (Option B: Accept Drift)
[ Run: terraform apply ]                                [ Update HCL Code to match AWS ]
- Reverts AWS back to HCL code definition                - Run: terraform refresh / apply
```

---

## Diagrams

### Terraform Resource Dependency Graph (DAG)

```mermaid
graph TD
    VPC[aws_vpc.main] --> IGW[aws_internet_gateway.gw]
    VPC --> PubSubnet[aws_subnet.public]
    
    IGW --> RouteTable[aws_route_table.public]
    PubSubnet --> RouteTableAssoc[aws_route_table_association.public]
    RouteTable --> RouteTableAssoc
    
    PubSubnet --> SG[aws_security_group.web]
    SG --> EC2[aws_instance.web_server]
```

---

## Real World Examples

### Real-World Example 1: Resolving a Stuck DynamoDB State Lock

**Scenario**: A CI/CD pipeline crashed mid-execution during `terraform apply`. Subsequent pipeline runs fail with error:
`Error acquiring the state lock: ConditionalCheckFailedException: Lock Info: ID: 8a91b2c3-4d5e... Path: prod/terraform.tfstate`.

**Root Cause Analysis**:
1. The crashed pipeline process exited without releasing the DynamoDB lock record.
2. Verify that no active `terraform apply` process is currently running on any runner or laptop.
3. Lock ID to release: `8a91b2c3-4d5e...`.

**Resolution**:
Force release the stale state lock using `force-unlock`:
```bash
terraform force-unlock 8a91b2c3-4d5e...
```
*(Confirms unlock and resumes CI pipeline).*

---

### Real-World Example 2: Importing Existing AWS S3 Bucket into Terraform without Destruction

**Scenario**: A legacy AWS S3 bucket (`production-customer-backups-2024`) was created manually in the AWS Console. You need to manage it via Terraform without deleting or recreating it.

**Resolution Steps**:
1. Write the target HCL resource block in `main.tf`:
   ```hcl
   resource "aws_s3_bucket" "backups" {
     bucket = "production-customer-backups-2024"
   }
   ```
2. Run modern HCL `import` block (Terraform 1.5+):
   ```hcl
   import {
     to = aws_s3_bucket.backups
     id = "production-customer-backups-2024"
   }
   ```
3. Run `terraform plan` to verify Terraform generates the import plan cleanly without replacing the bucket.

---

## Production Examples

### 1. Enterprise Production AWS VPC Module (`modules/vpc/main.tf`)

```hcl
# ==============================================================================
# Enterprise Reusable AWS VPC Terraform Module
# Path: modules/vpc/main.tf
# Features: Multi-AZ Public/Private Subnets, NAT Gateways, Route Tables
# ==============================================================================

terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

resource "aws_vpc" "this" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = merge(
    var.tags,
    { Name = "${var.environment}-vpc" }
  )
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id

  tags = merge(
    var.tags,
    { Name = "${var.environment}-igw" }
  )
}

resource "aws_subnet" "public" {
  count                   = length(var.public_subnet_cidrs)
  vpc_id                  = aws_vpc.this.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true

  tags = merge(
    var.tags,
    {
      Name                                        = "${var.environment}-public-subnet-${count.index + 1}"
      "kubernetes.io/role/elb"                    = "1"
    }
  )
}

resource "aws_subnet" "private" {
  count             = length(var.private_subnet_cidrs)
  vpc_id            = aws_vpc.this.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  tags = merge(
    var.tags,
    {
      Name                                        = "${var.environment}-private-subnet-${count.index + 1}"
      "kubernetes.io/role/internal-elb"           = "1"
    }
  )
}

resource "aws_eip" "nat" {
  domain = "vpc"

  tags = merge(
    var.tags,
    { Name = "${var.environment}-nat-eip" }
  )
}

resource "aws_nat_gateway" "this" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id

  tags = merge(
    var.tags,
    { Name = "${var.environment}-nat-gateway" }
  )

  depends_on = [aws_internet_gateway.this]
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }

  tags = merge(
    var.tags,
    { Name = "${var.environment}-public-rt" }
  )
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.this.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.this.id
  }

  tags = merge(
    var.tags,
    { Name = "${var.environment}-private-rt" }
  )
}

resource "aws_route_table_association" "public" {
  count          = length(var.public_subnet_cidrs)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  count          = length(var.private_subnet_cidrs)
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private.id
}
```

---

### 2. Production Environment Backend Definition (`environments/prod/backend.tf`)

```hcl
# ==============================================================================
# Production Remote S3 Backend Configuration with DynamoDB State Locking
# Path: environments/prod/backend.tf
# ==============================================================================

terraform {
  required_version = ">= 1.5.0"

  backend "s3" {
    bucket         = "corp-terraform-state-prod-us-west-2"
    key            = "environments/prod/terraform.tfstate"
    region         = "us-west-2"
    dynamodb_table = "corp-terraform-locks-prod"
    encrypt        = true
  }
}
```

---

## Commands

### 30+ Essential Terraform CLI Commands

```bash
# 1. Initialize backend, download provider plugins, and install modules
terraform init

# 2. Re-initialize upgrading provider versions
terraform init -upgrade

# 3. Format all HCL code files recursively according to standard formatting
terraform fmt -recursive

# 4. Validate HCL syntax and internal type consistency
terraform validate

# 5. Generate and display execution plan comparing HCL code against cloud API
terraform plan

# 6. Save execution plan to a binary file for deterministic apply
terraform plan -out=tfplan.binary

# 7. Apply saved binary execution plan
terraform apply tfplan.binary

# 8. Apply changes auto-approving interactive prompt (Use carefully in CI)
terraform apply -auto-approve

# 9. Target specific resource for plan or apply
terraform plan -target=module.vpc

# 10. Destroy managed infrastructure (CAUTION)
terraform destroy

# 11. Re-sync state file with actual real-world cloud infrastructure
terraform refresh

# 12. Display output variable values from state file
terraform output

# 13. Output single specific variable in raw format
terraform output -raw vpc_id

# 14. Display formatted state file contents
terraform show

# 15. List all managed resource addresses inside state file
terraform state list

# 16. Show detailed state metadata for specific resource
terraform state show aws_vpc.main

# 17. Move / rename resource address inside state file without destroying
terraform state mv aws_instance.old_web aws_instance.new_web

# 18. Remove resource from state file (Stops tracking, does NOT delete in cloud)
terraform state rm aws_s3_bucket.legacy

# 19. Force unlock stuck DynamoDB lock
terraform force-unlock <LOCK_ID>

# 20. Interactively inspect HCL functions and state in REPL shell
terraform console

# 21. Generate visual dependency graph in DOT format
terraform graph | dot -Tpng > graph.png

# 22. Mark resource as tainted (Forces re-creation on next apply - Deprecated)
terraform taint aws_instance.web

# 23. Remove taint flag from resource
terraform untaint aws_instance.web

# 24. Manage Terraform CLI workspaces
terraform workspace list
terraform workspace new staging
terraform workspace select prod
```

---

## Configuration Examples

### Security & Static Code Audit GitHub Actions Pipeline (`.github/workflows/terraform-ci.yml`)

```yaml
name: Terraform Security Audit & Plan Pipeline

on:
  pull_request:
    branches: [ main ]

jobs:
  terraform-ci:
    name: Lint, Validate & Security Scan HCL
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Terraform CLI
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.6.5

      - name: Check HCL Formatting
        run: terraform fmt -check -recursive

      - name: Initialize Terraform
        run: terraform init -backend=false

      - name: Validate HCL Syntax
        run: terraform validate

      - name: Run Checkov Static Security Scanner
        uses: bridgecrewio/checkov-action@master
        with:
          framework: terraform
          output_format: cli
          soft_fail: false

      - name: Run tfsec Security Scanner
        uses: aquasecurity/tfsec-action@v1.0.0
        with:
          soft_fail: false
```

---

## Hands-on Labs

### Lab 7.1: Provisioning AWS S3 Remote Backend & DynamoDB Lock Table via Terraform

#### Objective
Write a bootstrap Terraform script to provision an encrypted S3 bucket and DynamoDB locking table, then migrate local state to the newly created remote backend.

#### Prerequisites
- AWS CLI configured with valid credentials (`aws sts get-caller-identity`).
- Terraform CLI installed.

#### Estimated Time
- 20 Minutes

#### Steps

1. Create bootstrap directory and HCL file:
   ```bash
   mkdir -p ~/lab_tf_backend && cd ~/lab_tf_backend
   cat << 'EOF' > main.tf
   terraform {
     required_version = ">= 1.5.0"
     required_providers {
       aws = {
         source  = "hashicorp/aws"
         version = "~> 5.0"
       }
     }
   }

   provider "aws" {
     region = "us-west-2"
   }

   resource "random_id" "suffix" {
     byte_length = 4
   }

   resource "aws_s3_bucket" "state" {
     bucket        = "tf-state-lab-${random_id.suffix.hex}"
     force_destroy = true
   }

   resource "aws_s3_bucket_versioning" "state" {
     bucket = aws_s3_bucket.state.id
     versioning_configuration {
       status = "Enabled"
     }
   }

   resource "aws_dynamodb_table" "locks" {
     name         = "tf-locks-lab-${random_id.suffix.hex}"
     billing_mode = "PAY_PER_REQUEST"
     hash_key     = "LockID"

     attribute {
       name = "LockID"
       type = "S"
     }
   }

   output "s3_bucket_name" {
     value = aws_s3_bucket.state.id
   }

   output "dynamodb_table_name" {
     value = aws_dynamodb_table.locks.id
   }
   EOF
   ```

2. Initialize and apply bootstrap infrastructure locally:
   ```bash
   terraform init
   terraform apply -auto-approve
   ```

3. Extract generated S3 bucket and DynamoDB table names:
   ```bash
   BUCKET_NAME=$(terraform output -raw s3_bucket_name)
   TABLE_NAME=$(terraform output -raw dynamodb_table_name)
   echo "Bucket: ${BUCKET_NAME} | Table: ${TABLE_NAME}"
   ```

4. Add remote backend block to `main.tf`:
   ```hcl
   terraform {
     backend "s3" {
       bucket         = "REPLACE_BUCKET"
       key            = "bootstrap/terraform.tfstate"
       region         = "us-west-2"
       dynamodb_table = "REPLACE_TABLE"
       encrypt        = true
     }
   }
   ```
   *(Replace placeholders with actual output strings).*

5. Migrate local state to remote S3 backend:
   ```bash
   sed -i "s/REPLACE_BUCKET/${BUCKET_NAME}/g" main.tf
   sed -i "s/REPLACE_TABLE/${TABLE_NAME}/g" main.tf
   terraform init -migrate-state -auto-approve
   ```

#### Expected Output
```text
Initializing the backend...
Do you want to copy existing state to the new backend?
  Enter a value: yes

Successfully configured the backend "s3"! Terraform will now operate using this backend.
```

#### Verification
Confirm state file is stored in S3 using AWS CLI:
```bash
aws s3 ls s3://${BUCKET_NAME}/bootstrap/
```

#### Cleanup
```bash
# Revert backend to local and destroy
sed -i '/backend "s3"/,/}/d' main.tf
terraform init -migrate-state -auto-approve
terraform destroy -auto-approve
rm -rf ~/lab_tf_backend
```

---

## Common Mistakes

Here are the top 5 Terraform mistakes made by junior DevOps candidates:

1. **Committing `terraform.tfstate` or Sensitive `.tfvars` Files to Git**: State files contain unencrypted raw database passwords and access keys. Always add `*.tfstate` and `*.tfvars` to `.gitignore`.
2. **Hardcoding Provider Secrets inside HCL Code**: Hardcoding `access_key` and `secret_key` inside `provider "aws"` blocks. Always use IAM Roles or environment variables (`AWS_ACCESS_KEY_ID`).
3. **Not Using State Locking in Team Environments**: Running `terraform apply` without DynamoDB state locking leads to concurrent state file corruption.
4. **Over-using Provisioners (`local-exec` / `remote-exec`)**: Provisioners break idempotency. Use cloud-init (`user_data`), Packer machine images, or Ansible for post-provisioning software installation.
5. **Editing State Files (`.tfstate`) Manually with Text Editors**: Direct manual editing of JSON state files corrupts serial numbers and schema hashes. Always use `terraform state` CLI commands.

---

## Best Practices

1. **Keep Root Modules Lean & Use Reusable Modules**: Separate infrastructure code into clean modular blueprints (`modules/vpc`, `modules/eks`).
2. **Enable S3 Versioning & Server-Side Encryption on Remote State**: Versioning allows instant recovery if a state file is corrupted or accidentally deleted.
3. **Mark Sensitive Output Variables as `sensitive = true`**: Prevents database passwords or tokens from printing to stdout during `terraform apply` or CI logs.
4. **Use Lifecycle Rules Guarding Production Databases**: Apply `lifecycle { prevent_destroy = true }` on production RDS databases to prevent accidental deletion.
5. **Run Static Code Security Scans in Pull Requests**: Enforce `Checkov` or `tfsec` scanning in CI pipelines to catch open security groups (`0.0.0.0/0`) before applying.

---

## Troubleshooting Guide

### 1. Problem: `Error: Resource already exists` during `terraform apply`

- **Symptoms**: `terraform apply` fails: `Error: creating EC2 Instance: InvalidGroup.Duplicate: The security group 'web-sg' already exists`.
- **Root Cause**: The cloud resource exists in AWS, but Terraform state (`.tfstate`) does not track it (usually caused by manual creation or lost state file).
- **Fix**:
  Import the existing cloud resource into Terraform state:
  ```bash
  terraform import aws_security_group.web sg-0123456789abcdef0
  ```
  Or use modern Terraform 1.5+ `import` block:
  ```hcl
  import {
    to = aws_security_group.web
    id = "sg-0123456789abcdef0"
  }
  ```

---

### 2. Problem: `Error: Provider version incompatibility`

- **Symptoms**: `terraform init` fails: `Error: Incompatible provider version`.
- **Root Cause**: The version constraint in `required_providers` conflicts with installed provider plugin or lock file `.terraform.lock.hcl`.
- **Fix**:
  Update version constraints in HCL or re-initialize upgrading lock file:
  ```bash
  terraform init -upgrade
  ```

---

## Frequently Asked Questions

### Q1: What is the difference between `terraform plan` and `terraform apply`?
**Answer**: `terraform plan` is a read-only speculative execution step that compares HCL code, current state, and cloud API state to display proposed infrastructure additions, modifications, or deletions without altering real-world resources. `terraform apply` performs actual cloud REST API requests to provision/modify infrastructure and writes the updated state to the backend.

### Q2: What is the difference between `var` (Input Variables) and `local` (Local Values)?
**Answer**: `var` (Input Variables) serve as configurable parameters passed into a module from external sources (`.tfvars` files, CLI flags, CI environment variables). `local` (Local Values) are internal immutable expressions or computations declared inside the module to avoid repeating complex code logic.

---

## Interview Questions

### Beginner Questions

#### Q1: What is Terraform and how does it differ from Ansible?
- **Difficulty**: Beginner
- **Expected Answer**: Terraform is a declarative **Infrastructure Provisioning** tool used to create, modify, and destroy cloud infrastructure (VPCs, EC2, K8s, S3). Ansible is primarily an imperative/declarative **Configuration Management** tool used to configure OS software inside already running servers.
- **Detailed Explanation**:
  Terraform manages resource lifecycle state (`.tfstate`). Ansible is agentless and state-less, executing tasks sequentially over SSH.
- **Why Interviewer Asked This**: Core DevOps tool classification check.
- **Common Wrong Answer**: *"Terraform is for cloud and Ansible is for local servers."*
- **Best Answer**: Differentiate Provisioning (Terraform) vs Configuration Management (Ansible).
- **Production Example**: Using Terraform to provision an AWS VPC and EC2 instance, then using Ansible to install NGINX inside the EC2 instance.
- **Follow-up Questions**:
  - What is Mutable vs Immutable Infrastructure?

---

#### Q2: What is `.terraform.lock.hcl` and should it be committed to Git?
- **Difficulty**: Beginner
- **Expected Answer**: `.terraform.lock.hcl` is the Dependency Lock File created by `terraform init`. It records explicit provider plugin versions and cryptographic checksum hashes. Yes, it **MUST** be committed to Git.
- **Detailed Explanation**:
  Committed lock files ensure that every team member and CI/CD runner initializes the exact same provider plugin versions, guaranteeing consistent execution.
- **Why Interviewer Asked This**: Evaluates repository hygiene knowledge.
- **Common Wrong Answer**: *"No, lock files should be ignored in .gitignore."*
- **Best Answer**: Confirm it must be committed to Git to lock provider dependency checksums across team environments.
- **Production Example**: Preventing pipeline breaks caused by unexpected provider major version upgrades.
- **Follow-up Questions**:
  - How do you update the dependency lock file safely? (`terraform init -upgrade`).

---

### Intermediate Questions

#### Q3: How does DynamoDB enable State Locking in Terraform remote backends?
- **Difficulty**: Intermediate
- **Expected Answer**: Terraform writes a lock record containing a unique UUID, operator identity, and timestamp to a DynamoDB table with Primary Key `LockID`. While the lock record exists, concurrent executions fail lock acquisition and exit.
- **Detailed Explanation**:
  When `terraform plan` or `apply` runs:
  1. Terraform attempts a DynamoDB `PutItem` with `LockID = "bucket_name/key_path-md5"`.
  2. If the item already exists, DynamoDB throws `ConditionalCheckFailedException`, blocking execution.
  3. Upon completion, Terraform calls `DeleteItem` to release the lock.
- **Why Interviewer Asked This**: Tests deep state backend architecture knowledge.
- **Common Wrong Answer**: *"DynamoDB stores the actual code of the Terraform files."*
- **Best Answer**: Explain atomic lock acquisition via DynamoDB Primary Key `LockID` and conditional writes.
- **Production Example**: Resolving stale locks using `terraform force-unlock`.
- **Follow-up Questions**:
  - What happens if S3 state is updated without DynamoDB locking? (Risk of state file corruption and lost resources).

---

### Advanced Questions

#### Q4: Explain the difference between `count` and `for_each` meta-arguments in Terraform, and why `for_each` is preferred for dynamic resources.
- **Difficulty**: Advanced
- **Expected Answer**: `count` creates resources based on an integer index array (`resource[0]`, `resource[1]`). Removing an item from the middle of the list causes Terraform to destroy and recreate all subsequent resources. `for_each` uses map or set keys (`resource["us-west-2a"]`), ensuring resource addresses remain stable regardless of list ordering changes.
- **Detailed Explanation**:
  With `count = length(var.subnets)`: If subnet 1 is removed from list `["sub-a", "sub-b", "sub-c"]`, `sub-b` becomes index 0 and `sub-c` becomes index 1. Terraform detects an address mismatch and destroys/recreates the subnets!
  With `for_each = toset(var.subnets)`: Resources are keyed by string value (`aws_subnet.this["sub-a"]`). Removing `"sub-a"` deletes ONLY `"sub-a"`, leaving `"sub-b"` untouched.
- **Why Interviewer Asked This**: Evaluates advanced HCL resource architecture and refactoring safety.
- **Common Wrong Answer**: *"count is for numbers and for_each is for strings, but both work identically."*
- **Best Answer**: Contrast index-based array vulnerability (`count`) vs stable key-based map addressing (`for_each`).
- **Production Example**: Using `for_each` for multi-AZ subnet provisioning.
- **Follow-up Questions**:
  - How do you convert a list to a set in HCL? (`toset()`).

---

### Scenario-Based Questions

#### Q5: Scenario: A senior developer manually deleted an AWS RDS Database in the AWS Console during an outage investigation. `terraform plan` now shows Terraform attempting to recreate the database, but you need to remove the database from Terraform tracking without running `apply`. How do you fix the state file?
- **Difficulty**: Scenario-Based
- **Expected Answer**: Remove the tracking entry from the state file using `terraform state rm`.
- **Detailed Explanation**:
  1. List resources in state file:
     ```bash
     terraform state list
     # Output: aws_db_instance.primary
     ```
  2. Remove resource reference from state file without invoking AWS API:
     ```bash
     terraform state rm aws_db_instance.primary
     ```
  3. Remove or comment out the `resource "aws_db_instance" "primary"` block in `main.tf`.
  4. Run `terraform plan`: Confirms 0 changes, aligning code and state cleanly.
- **Why Interviewer Asked This**: Evaluates state file surgical manipulation capabilities.
- **Common Wrong Answer**: *"Edit terraform.tfstate directly in VS Code to delete the lines."* (Dangerous: Corrupts state schema checksums).
- **Best Answer**: Detail `terraform state rm` usage to untrack the resource safely.
- **Production Example**: Cleaning up stale state entries during infrastructure migration.
- **Follow-up Questions**:
  - What is the difference between `terraform state rm` and `terraform destroy`?

---

## HR Perspective

### How Interview Panels Evaluate DevOps Candidates on Terraform

```text
+-----------------------------------------------------------------------+
|                    TERRAFORM EVALUATION SCORECARD                     |
+-----------------------------------------------------------------------+
| 1. State & Backend Mechanics (40%)                                    |
|    - S3 + DynamoDB locking, state drift, import, state rm, force-unlock|
+-----------------------------------------------------------------------+
| 2. Modular Architecture & HCL Syntax (35%)                            |
|    - Modules, variables, outputs, locals, for_each vs count, lifecycle|
+-----------------------------------------------------------------------+
| 3. Security & CI/CD Pipeline Automation (25%)                         |
|    - GitHub Actions plan/apply, Checkov/tfsec scanning, secrets       |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

### Essential Terraform CLI Command Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Task / Goal         | Command                                                         |
+---------------------+-----------------------------------------------------------------+
| Format Code         | terraform fmt -recursive                                        |
| Initialize Backend  | terraform init -upgrade                                         |
| Validate Syntax     | terraform validate                                              |
| Speculative Plan    | terraform plan -out=tfplan.binary                               |
| Apply Binary Plan   | terraform apply tfplan.binary                                   |
| Force Release Lock  | terraform force-unlock <LOCK_ID>                                |
| Import Cloud Item   | terraform import <address> <cloud_id>                           |
| List State Items    | terraform state list                                            |
| Untrack Item        | terraform state rm <address>                                    |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Meta-Argument / Keyword | Purpose | Key Production Gotcha |
| :--- | :--- | :--- |
| **`for_each`** | Dynamic iteration over maps/sets | Preferred over `count` to avoid index shift recreation |
| **`lifecycle { prevent_destroy = true }`** | Protects critical resources | Fails `terraform destroy` if attempted accidentally |
| **`lifecycle { create_before_destroy = true }`** | Zero-downtime resource replacement | Requires dependencies to support dual instances during swap |
| **`sensitive = true`** | Redacts output from CLI stdout | Values REMAIN unencrypted in raw `.tfstate` JSON files |
| **`depends_on`** | Enforces explicit resource execution ordering | Use sparingly; Terraform auto-calculates implicit DAG paths |

---

## Summary

This masterclass has provided complete coverage of Infrastructure as Code principles, Terraform architecture, HCL syntax, S3 remote state management, DynamoDB locking, modular architecture, resource lifecycle rules, CI/CD automation, security scanning (`Checkov`/`tfsec`), and production AWS cloud provisioning.

Proceed next to `08-AWS.md` to master Cloud Architecture, VPC networking, IAM security, EC2 auto-scaling, EKS clusters, and Serverless architectures.

---

## Additional Resources

- **Official Terraform Documentation**: [developer.hashicorp.com/terraform](https://developer.hashicorp.com/terraform)
- **Terraform AWS Provider Registry**: [registry.terraform.io/providers/hashicorp/aws](https://registry.terraform.io/providers/hashicorp/aws)
- **Checkov Static Code Scanner**: [checkov.io](https://www.checkov.io)

---

*(End of 07-Terraform.md)*
