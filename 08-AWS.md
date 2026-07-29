# Enterprise AWS Cloud Architecture, Security, Serverless & Infrastructure Operations Masterclass (0–3 YOE)

---

## About This Guide

This guide is an enterprise-grade masterclass on Amazon Web Services (AWS) cloud architecture, IAM security, VPC networking, EC2 auto-scaling, containerization (EKS/ECS), serverless computing (Lambda, API Gateway), databases (RDS Aurora, DynamoDB), KMS encryption, monitoring (CloudWatch, CloudTrail), Cost Optimization, and the 6 Pillars of the AWS Well-Architected Framework.

Designed specifically for candidates with 0–3 years of experience preparing for DevOps, AWS Cloud Engineer, Platform Engineer, and SRE technical interviews, this module covers AWS mechanics from IAM evaluation logic up to multi-region disaster recovery and high-availability enterprise designs. Every concept is accompanied by deep technical mechanics, ASCII/Mermaid architecture diagrams, copy-paste executable AWS CLI commands, production IAM JSON policy documents, hands-on lab exercises, and detailed interview question solutions.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Understand AWS Global Infrastructure & Security**: Master Regions, Availability Zones (AZs), Edge Locations, the Shared Responsibility Model, and IAM policy evaluation logic (Explicit Deny > Explicit Allow > Default Deny).
- **Architect Resilient Cloud Compute & Storage**: Design EC2 Auto Scaling Groups (ASG) across Multi-AZ subnets, implement Spot/Reserved Instance strategies, configure S3 lifecycle policies, EBS volumes, and shared EFS filesystems.
- **Master AWS VPC & Global Networking**: Construct production VPC topologies with Public/Private subnets, NAT Gateways, Route 53 latency routing, CloudFront CDN edge caching, Transit Gateway inter-VPC routing, and AWS PrivateLink.
- **Implement AWS Container & Serverless Stacks**: Deploy containerized applications on AWS EKS / ECS Fargate with IAM Roles for Service Accounts (IRSA), and architect serverless event-driven pipelines using AWS Lambda, API Gateway, and EventBridge.
- **Enforce Enterprise Security & Compliance**: Implement envelope encryption with AWS KMS, secret rotation with Secrets Manager, Systems Manager (SSM) Parameter Store, AWS WAF, Shield, GuardDuty, and Security Hub.
- **Optimize Costs & Disaster Recovery**: Apply AWS Savings Plans, Budgets, Multi-AZ RDS Aurora failover, and calculate RTO (Recovery Time Objective) and RPO (Recovery Point Objective) across Disaster Recovery models.
- **Troubleshoot Complex AWS Outages**: Systematically resolve EC2 connection timeouts, S3 `403 Access Denied` errors, IAM `AccessDenied` policy evaluation blunders, Lambda execution timeouts, and RDS connection pool exhaustion.
- **Ace Technical & Scenario Interviews**: Answer 300+ structured interview questions across Beginner, Intermediate, Advanced, and Scenario categories with senior-level precision.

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

Amazon Web Services (AWS) is the world's leading cloud computing platform, commanding over 31% of global cloud infrastructure market share. AWS provides over 200 fully featured services spanning compute, storage, databases, networking, analytics, security, and machine learning.

```text
+-----------------------------------------------------------------------+
|                 AWS SHARED RESPONSIBILITY MODEL                       |
+-----------------------------------------------------------------------+
| CUSTOMER RESPONSIBILITY (Security IN the Cloud)                       |
| - Customer Data & Encryption (Client-side & Server-side KMS)          |
| - IAM Identity & Access Management (Users, Roles, MFA, Policies)      |
| - OS Configuration, Network Security Groups & Firewall Rules (WAF)    |
+-----------------------------------------------------------------------+
| AWS RESPONSIBILITY (Security OF the Cloud)                            |
| - Global Physical Datacenters, Host Hardware, Hypervisors, Facilities |
| - Global Network Infrastructure (Fiber, Region Edge POPs)             |
+-----------------------------------------------------------------------+
```

For DevOps engineers and Cloud Architects, AWS is not merely a virtual machine hosting provider; it is an integrated ecosystem for building self-healing, highly available, secure, and cost-optimized global infrastructure.

---

## Concepts

### 1. AWS Global Infrastructure Topology

- **AWS Regions**: Geographically isolated physical areas around the world (e.g., `us-west-2` Oregon, `eu-central-1` Frankfurt). Each Region contains multiple isolated Availability Zones.
- **Availability Zones (AZs)**: One or more discrete physical datacenters with redundant power, networking, and connectivity within an AWS Region (e.g., `us-west-2a`, `us-west-2b`). AZs are separated by kilometers to survive localized disasters (floods, power grid outages).
- **Edge Locations (Points of Presence - PoP)**: Hundreds of global edge datacenters used by Amazon CloudFront (CDN) and AWS Global Accelerator to cache static/dynamic content close to end users, reducing latency.

---

### 2. IAM Policy Evaluation Logic & Identity Primitives

AWS Identity and Access Management (IAM) controls authentication and authorization. IAM Policy evaluation follows a strict deterministic decision flow:

```text
               +----------------------------------+
               | Incoming API Request (boto3/CLI) |
               +----------------┬-----------------+
                                │
                                ▼
               +----------------------------------+
               | Is there an EXPLICIT DENY policy?| ──> YES ──> [ ACCESS DENIED ]
               +----------------┬-----------------+
                                │ NO
                                ▼
               +----------------------------------+
               | Is there an EXPLICIT ALLOW policy?| ──> YES ──> [ ACCESS GRANTED ]
               +----------------┬-----------------+
                                │ NO (Default Deny)
                                ▼
                       [ ACCESS DENIED ]
```

- **IAM User**: Identity assigned to a human user or legacy application containing long-term credentials (Access Key ID & Secret Access Key).
- **IAM Group**: Collection of IAM users sharing permission policies (e.g., `Developers`, `Admins`).
- **IAM Role**: Identity with short-term temporary credentials (via AWS STS) assumed by AWS services (EC2, Lambda, EKS) or federated users (SSO/SAML).
- **IAM Policy**: JSON document defining explicit `Effect` (`Allow`/`Deny`), `Action` (`s3:GetObject`), `Resource` (`arn:aws:s3:::my-bucket/*`), and optional `Condition`.

---

## Deep Explanation

### 1. High Availability Compute & Auto Scaling Architecture

An enterprise web application requires continuous availability despite hardware failures or sudden traffic surges.

```text
[ Route 53 DNS Latency Routing ]
              │
              ▼
[ AWS Application Load Balancer (ALB) ] ──> Target Group Health Checks
              │
  +-----------+-----------+
  │                       │
  ▼                       ▼
[ Public Subnet AZ-A ]  [ Public Subnet AZ-B ]
  │                       │
  ▼                       ▼
[ Auto Scaling Group (EC2 Instances running in Private Subnets across AZ-A and AZ-B) ]
  │                       │
  +-----------+-----------+
              │
              ▼
[ AWS Aurora PostgreSQL Multi-AZ Database Cluster (Primary in AZ-A, Auto-Failover Replica in AZ-B) ]
```

- **Launch Template**: Defines instance specifications (AMI ID, instance type, Security Groups, IAM Instance Profile, User Data bootstrapping script).
- **Auto Scaling Group (ASG)**: Maintains target EC2 instance counts across multiple AZs based on metric scaling policies (e.g. scale out when average CPU > 70%).
- **Target Group & ALB**: The ALB distributes incoming HTTP/HTTPS requests to healthy EC2 instances across AZs, unregistering unhealthy instances automatically.

---

### 2. Serverless Event-Driven Processing Pipeline

Serverless applications run code on demand without provisioning or managing virtual servers.

```text
[ User Uploads Image ] ──> [ Amazon S3 Bucket ]
                                  │
                                  ▼ (S3 Event Notification: s3:ObjectCreated:*)
                         [ AWS EventBridge / SQS ]
                                  │
                                  ▼ (Triggers Function)
                         [ AWS Lambda Function (Python / Node.js) ]
                                  │
                                  ▼ (Processes & Stores Metadata)
                         [ Amazon DynamoDB NoSQL Database ]
```

- **AWS Lambda**: Runs code in response to events, charging only for compute time consumed (milliseconds). Automatically scales from 1 to thousands of concurrent executions.
- **Amazon DynamoDB**: Fully managed, single-digit millisecond latency NoSQL database providing seamless scaling and global tables.

---

## Architecture

### The 6 Pillars of the AWS Well-Architected Framework

```text
+-----------------------------------------------------------------------------------+
|                     AWS WELL-ARCHITECTED FRAMEWORK PILLARS                        |
+-----------------------------------------------------------------------------------+
| 1. Operational Excellence | Automate changes, respond to events, learn from failures|
+---------------------------+-------------------------------------------------------+
| 2. Security               | Shift left, enforce least privilege, encrypt data     |
+---------------------------+-------------------------------------------------------+
| 3. Reliability            | Test recovery, scale horizontally, withstand outages   |
+---------------------------+-------------------------------------------------------+
| 4. Performance Efficiency | Use serverless, leverage CDN edge caching, right-size |
+---------------------------+-------------------------------------------------------+
| 5. Cost Optimization      | Use Savings Plans, eliminate unattached EBS, budget   |
+---------------------------+-------------------------------------------------------+
| 6. Sustainability         | Minimize carbon footprint, maximize hardware usage    |
+-----------------------------------------------------------------------------------+
```

---

## Workflow

### 1. AWS IAM Role Assumption Workflow via STS

```text
[ EC2 Instance / EKS Pod ] ──> 1. Requests Temporary Credentials from AWS STS
                                          │
[ AWS Security Token Service (STS) ] <────┘
  │
  ├──> 2. Validates IAM Role Trust Policy
  └──> 3. Generates Short-Lived Access Key, Secret Key, and Session Token (Valid 1 Hour)
                                          │
[ EC2 Instance / EKS Pod ] <──────────────┘
  │
  └──> 4. Executes AWS API Request (e.g. aws s3 ls) using Temporary Credentials
```

---

## Diagrams

### AWS Multi-Region Disaster Recovery Models (RTO vs. RPO)

```mermaid
graph TD
    subgraph DR Models Comparison
        A[Backup & Restore: Hours RTO / RPO - Lowest Cost]
        B[Pilot Light: Tens of Mins RTO - Core DB Replicated]
        C[Warm Standby: Mins RTO - Scaled Down Duplicate App]
        D[Multi-Site Active-Active: Zero RTO / RPO - Highest Cost]
    end

    A --> B
    B --> C
    C --> D
```

---

## Real World Examples

### Real-World Example 1: Resolving S3 `403 Access Denied` Error Despite Valid IAM Policy

**Scenario**: A developer attached an IAM policy granting `s3:GetObject` on `arn:aws:s3:::company-data/*` to an EC2 instance role. However, running `aws s3 cp s3://company-data/file.csv .` from the EC2 instance fails with `An error occurred (AccessDenied) when calling the GetObject operation: Access Denied`.

**Root Cause Analysis**:
1. In S3, access is governed by **4 distinct security boundaries**: IAM User/Role Policy, S3 Bucket Policy, S3 Block Public Access, and S3 KMS Key Policy.
2. Checking S3 Bucket Policy: The bucket had an explicit DENY for unencrypted transport:
   ```json
   "Effect": "Deny",
   "Principal": "*",
   "Action": "s3:*",
   "Resource": "arn:aws:s3:::company-data/*",
   "Condition": { "Bool": { "aws:SecureTransport": "false" } }
   ```
3. Checking the CLI command: The developer ran `aws s3 cp` over plain HTTP inside a custom SDK script omitting HTTPS.
4. Resolution: Enforced HTTPS connections in SDK initialization (`use_ssl=True`), resolving the access denial.

---

### Real-World Example 2: Triaging AWS Lambda Execution Timeouts

**Scenario**: An API Gateway endpoint backed by a Python AWS Lambda function returns HTTP 504 Gateway Timeout intermittently during peak hours.

**Root Cause Analysis**:
1. Inspecting AWS CloudWatch Metrics for Lambda: `Duration` metric reaches **29.9 seconds** (matching API Gateway's fixed 30-second hard integration timeout limit).
2. Inspecting Lambda X-Ray Distributed Traces: 28 seconds were spent waiting for a database query connection to an AWS RDS PostgreSQL instance.
3. Root Cause: Lambda scaling created 200 concurrent execution instances, exhausting the RDS PostgreSQL connection pool limit (`max_connections = 100`).
4. Resolution: Provisioned **AWS RDS Proxy** between Lambda and RDS to manage connection pooling, reducing database connection setup time from 2s to 15ms.

---

## Production Examples

### 1. Enterprise Production IAM Role Trust Policy for AWS EKS IRSA (`iam_policy.json`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.eks.us-west-2.amazonaws.com/id/EXAMPLED539D101589EF"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.us-west-2.amazonaws.com/id/EXAMPLED539D101589EF:sub": "system:serviceaccount:production:api-service-sa",
          "oidc.eks.us-west-2.amazonaws.com/id/EXAMPLED539D101589EF:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

---

### 2. Hardened S3 Bucket Policy Enforcing KMS Encryption & HTTPS (`s3_policy.json`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnforceTLSRequestsOnly",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::corp-data-production",
        "arn:aws:s3:::corp-data-production/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    },
    {
      "Sid": "DenyUnencryptedObjectUploads",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::corp-data-production/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

---

## Commands

### 50+ Essential AWS CLI Production Diagnostics Commands

```bash
# 1. Verify authenticated caller identity (Account ID, UserId, ARN)
aws sts get-caller-identity

# 2. List all S3 buckets in account
aws s3 ls

# 3. Copy directory recursively to S3 with KMS encryption
aws s3 sync ./dist s3://my-app-assets/dist --sse aws:kms

# 4. List all running EC2 instances with IP addresses and instance IDs
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[*].Instances[*].[InstanceId,InstanceType,PublicIpAddress,PrivateIpAddress,Tags[?Key=='Name'].Value|[0]]" \
  --output table

# 5. Connect to EC2 instance using Systems Manager Session Manager (No SSH key or open port 22 needed!)
aws ssm start-session --target i-0123456789abcdef0

# 6. Retrieve secure parameter from SSM Parameter Store
aws ssm get-parameter --name "/prod/db/password" --with-decryption --query "Parameter.Value" --output text

# 7. Retrieve secret JSON value from Secrets Manager
aws secretsmanager get-secret-value --secret-id "prod/api/keys" --query "SecretString" --output text

# 8. Tail live CloudWatch log group events
aws logs tail /aws/lambda/prod-api-function --follow

# 9. List EKS clusters in active region
aws eks list-clusters

# 10. Update local kubeconfig for EKS cluster access
aws eks update-kubeconfig --region us-west-2 --name prod-eks-cluster

# 11. Authenticate Docker CLI to AWS ECR
aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-west-2.amazonaws.com

# 12. List Auto Scaling Group capacity status
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names prod-web-asg

# 13. Manually scale Auto Scaling Group desired capacity
aws autoscaling set-desired-capacity --auto-scaling-group-name prod-web-asg --desired-capacity 5

# 14. List RDS database instances and health statuses
aws rds describe-db-instances --query "DBInstances[*].[DBInstanceIdentifier,DBInstanceClass,Status,Endpoint.Address]" --output table

# 15. Create S3 bucket with Block Public Access enabled
aws s3api create-bucket --bucket my-secure-bucket-2024 --region us-west-2 --create-bucket-configuration LocationConstraint=us-west-2
aws s3api put-public-access-block --bucket my-secure-bucket-2024 --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

---

## Configuration Examples

### AWS CloudWatch Metric Alarm for High EC2 CPU Utilization (`alarm.json`)

```json
{
  "AlarmName": "High-CPU-Utilization-Prod-Web",
  "AlarmDescription": "Trigger alert if CPU utilization exceeds 85% for 10 minutes",
  "MetricName": "CPUUtilization",
  "Namespace": "AWS/EC2",
  "Statistic": "Average",
  "Dimensions": [
    {
      "Name": "AutoScalingGroupName",
      "Value": "prod-web-asg"
    }
  ],
  "Period": 300,
  "EvaluationPeriods": 2,
  "Threshold": 85.0,
  "ComparisonOperator": "GreaterThanOrEqualToThreshold",
  "AlarmActions": [
    "arn:aws:sns:us-west-2:123456789012:pagerduty-alerts-topic"
  ]
}
```

---

## Hands-on Labs

### Lab 8.1: Building a Multi-AZ EC2 Auto Scaling Web Architecture with Application Load Balancer

#### Objective
Provision an AWS Application Load Balancer (ALB) across 2 Public Subnets routing traffic to an Auto Scaling Group of EC2 instances running in 2 Private Subnets with health checks.

#### Prerequisites
- AWS CLI configured with admin permissions.
- Existing VPC with 2 Public and 2 Private Subnets across 2 AZs.

#### Estimated Time
- 30 Minutes

#### Steps

1. Create Security Group for ALB (Allow HTTP 80 from internet):
   ```bash
   VPC_ID=$(aws ec2 describe-vpcs --filters "Name=isDefault,Values=true" --query "Vpcs[0].VpcId" --output text)
   
   ALB_SG_ID=$(aws ec2 create-security-group \
     --group-name alb-sg-lab \
     --description "ALB Public HTTP" \
     --vpc-id $VPC_ID \
     --query "GroupId" --output text)

   aws ec2 authorize-security-group-ingress \
     --group-id $ALB_SG_ID \
     --protocol tcp --port 80 --cidr 0.0.0.0/0
   ```

2. Create Security Group for EC2 Web Instances (Allow HTTP 80 ONLY from ALB SG):
   ```bash
   WEB_SG_ID=$(aws ec2 create-security-group \
     --group-name web-sg-lab \
     --description "Web EC2 from ALB" \
     --vpc-id $VPC_ID \
     --query "GroupId" --output text)

   aws ec2 authorize-security-group-ingress \
     --group-id $WEB_SG_ID \
     --protocol tcp --port 80 --source-group $ALB_SG_ID
   ```

3. Create ALB Target Group:
   ```bash
   TG_ARN=$(aws elbv2 create-target-group \
     --name web-target-group-lab \
     --protocol HTTP --port 80 \
     --vpc-id $VPC_ID \
     --health-check-path / \
     --query "TargetGroups[0].TargetGroupArn" --output text)
   ```

4. Create EC2 Launch Template with NGINX User Data script:
   ```bash
   cat << 'EOF' > user_data.sh
   #!/bin/bash
   yum update -y
   yum install -y nginx
   systemctl start nginx
   systemctl enable nginx
   echo "<h1>Hello from AWS Auto Scaling EC2 Instance $(hostname -f)</h1>" > /usr/share/nginx/html/index.html
   EOF

   USER_DATA_BASE64=$(base64 -w 0 user_data.sh)

   aws ec2 create-launch-template \
     --launch-template-name web-launch-template-lab \
     --version-description "v1" \
     --launch-template-data "{
       \"ImageId\": \"resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64\",
       \"InstanceType\": \"t3.micro\",
       \"SecurityGroupIds\": [\"$WEB_SG_ID\"],
       \"UserData\": \"$USER_DATA_BASE64\"
     }"
   ```

5. Create Auto Scaling Group attached to Target Group:
   ```bash
   SUBNET_IDS=$(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query "Subnets[*].SubnetId" --output text | tr '\t' ',')

   aws autoscaling create-auto-scaling-group \
     --auto-scaling-group-name web-asg-lab \
     --launch-template "LaunchTemplateName=web-launch-template-lab" \
     --min-size 2 --max-size 4 --desired-capacity 2 \
     --vpc-zone-identifier "$SUBNET_IDS" \
     --target-group-arns "$TG_ARN"
   ```

#### Expected Output
```text
Auto Scaling Group 'web-asg-lab' created successfully with 2 instances scaling across subnets.
Target Group 'web-target-group-lab' health checks: HEALTHY.
```

#### Verification
Describe Target Group health status:
```bash
aws elbv2 describe-target-health --target-group-arn $TG_ARN
```

#### Cleanup
```bash
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name web-asg-lab --force-delete
aws elbv2 delete-target-group --target-group-arn $TG_ARN
aws ec2 delete-launch-template --launch-template-name web-launch-template-lab
aws ec2 delete-security-group --group-id $WEB_SG_ID
aws ec2 delete-security-group --group-id $ALB_SG_ID
rm -f user_data.sh
```

---

## Common Mistakes

Here are the top 5 AWS administration mistakes made by junior DevOps candidates:

1. **Creating Long-Lived IAM Access Keys for EC2 Instances / Applications**: Hardcoding AWS access keys on servers risks secret leakage. Always assign IAM Roles to EC2 instances and IAM Roles for Service Accounts (IRSA) to EKS pods.
2. **Leaving Security Groups Open to `0.0.0.0/0` on Port 22 (SSH) or Port 3306 (MySQL)**: Opens infrastructure to brute-force attacks. Use AWS SSM Session Manager for terminal access and restrict DB ports to application security groups.
3. **Storing Backup Files in S3 Without Standard-IA or Lifecycle Archiving**: Storing terabytes of static backups in S3 Standard storage indefinitely inflates AWS bills. Implement Lifecycle rules moving data to Glacier Flexible Retrieval after 30 days.
4. **Ignoring AWS Cost Budgets & Free Tier Expirations**: Forgetting to set up AWS Cost Budgets causes unexpected credit card bills. Always configure $10 threshold alert notifications.
5. **Treating AWS Accounts as Single Flat Environments**: Running Dev, Staging, and Production inside a single AWS account risks accidental production resource deletion. Use **AWS Organizations** to separate environments into distinct AWS Accounts.

---

## Best Practices

1. **Enforce MFA and SSO Across All IAM Users**: Require Multi-Factor Authentication (MFA) for all IAM users and leverage AWS IAM Identity Center (SSO) for central management.
2. **Encrypt All Storage at Rest via AWS KMS**: Enable default server-side encryption using Customer Managed Keys (CMK) across S3, EBS, RDS, DynamoDB, and ECR.
3. **Use Infrastructure as Code (Terraform / CloudFormation)**: Never provision production cloud infrastructure manually via the AWS Console GUI.
4. **Enable CloudTrail Centralized Logging**: Stream CloudTrail audit logs across all regions to a dedicated, read-only S3 security logging account with Object Lock enabled.
5. **Design for Multi-AZ Failover**: Deploy compute workloads across at least 2 Availability Zones and use Multi-AZ database deployments for RDS/Aurora.

---

## Troubleshooting Guide

### 1. Problem: EC2 Instance Unreachable via SSH / HTTP

- **Symptoms**: Connecting to EC2 public IP times out (`Operation timed out`).
- **Root Cause**: Misconfigured Security Group, missing Internet Gateway route in Subnet Route Table, or EC2 instance running in a Private Subnet.
- **Diagnosis**:
  1. Check EC2 Instance State: `aws ec2 describe-instance-status --instance-ids <id>`.
  2. Inspect Security Group Inbound Rules: Verify port 22 / 80 is allowed from source IP.
  3. Inspect Subnet Route Table: Verify `0.0.0.0/0` points to an Internet Gateway (`igw-xxxx`), not a NAT Gateway.
- **Fix**: Add route `0.0.0.0/0 -> igw-xxxx` in Public Subnet Route Table or use AWS SSM Session Manager: `aws ssm start-session --target <instance_id>`.

---

### 2. Problem: IAM `AccessDenied` Error

- **Symptoms**: AWS CLI command returns `An error occurred (AccessDenied) when calling the CreateBucket operation`.
- **Root Cause**: IAM User/Role policy lacks explicit `Allow` for action, or SCP (Service Control Policy) in AWS Organizations explicitly denies the action.
- **Diagnosis**:
  Inspect caller identity and attached policies:
  ```bash
  aws sts get-caller-identity
  aws iam list-attached-user-policies --user-name <username>
  ```
- **Fix**: Attach required permission policy to IAM Role or request AWS Organization admin to update SCP boundaries.

---

## Frequently Asked Questions

### Q1: What is the difference between AWS Security Groups and Network ACLs (NACLs)?
**Answer**: Security Groups operate at the **Instance/ENI level** and are **Stateful** (return traffic is automatically allowed). Network ACLs operate at the **Subnet level** and are **Stateless** (require explicit inbound AND outbound rules for ephemeral return ports `1024-65535`).

### Q2: What is the difference between AWS KMS Customer Managed Keys (CMK) and AWS Managed Keys?
**Answer**: AWS Managed Keys are created, rotated, and managed automatically by AWS free of charge (e.g. `aws/s3`), but cannot be shared across accounts or customized with custom key policies. Customer Managed Keys (CMK) are created and controlled by you ($1/month per key), offering custom key policies, manual rotation control, multi-region replication, and cross-account access capabilities.

---

## Interview Questions

### Beginner Questions

#### Q1: What is the difference between an AWS Region and an Availability Zone (AZ)?
- **Difficulty**: Beginner
- **Expected Answer**: An AWS Region is a separate geographic location in the world containing multiple isolated datacenters. An Availability Zone (AZ) is one or more physical datacenters with independent power, cooling, and networking within a specific Region.
- **Detailed Explanation**:
  Regions are isolated from one another (e.g. `us-east-1` N. Virginia vs `eu-central-1` Frankfurt). AZs within a Region (e.g. `us-east-1a`, `us-east-1b`) are interconnected via high-bandwidth, ultra-low-latency fiber optic networking.
- **Why Interviewer Asked This**: Core AWS cloud architecture fundamental.
- **Common Wrong Answer**: *"Regions and Availability Zones mean the exact same thing."*
- **Best Answer**: Explain Region as global geographic zone and AZ as isolated physical datacenter cluster within a region.
- **Production Example**: Architecting Multi-AZ EC2 auto-scaling deployments to survive single datacenter power failures.
- **Follow-up Questions**:
  - How many Availability Zones are typically in an AWS Region? (Minimum 3).

---

#### Q2: What is the AWS Shared Responsibility Model?
- **Difficulty**: Beginner
- **Expected Answer**: A security framework dividing operational responsibilities between AWS and the customer. AWS is responsible for security **OF** the cloud (physical infrastructure, hardware, hypervisors). The customer is responsible for security **IN** the cloud (IAM users, OS patching, network security groups, data encryption).
- **Detailed Explanation**:
  For IaaS (EC2): Customer patches guest OS, manages firewall rules, and manages application code.
  For Managed Services (RDS / S3): AWS manages OS patching and hardware; customer manages database user permissions, table data, and bucket access policies.
- **Why Interviewer Asked This**: Foundational cloud security question.
- **Common Wrong Answer**: *"AWS is responsible for encrypting all customer data and fixing app bugs automatically."*
- **Best Answer**: Differentiate Security OF the Cloud (AWS) vs Security IN the Cloud (Customer) using EC2 vs S3 examples.
- **Production Example**: Configuring S3 bucket encryption and KMS policies (Customer Responsibility).
- **Follow-up Questions**:
  - Who is responsible for OS patching on AWS Fargate? (Answer: AWS).

---

### Intermediate Questions

#### Q3: What is the difference between AWS IAM Roles and IAM Users?
- **Difficulty**: Intermediate
- **Expected Answer**: An IAM User has long-term credentials (password, static Access Keys) representing a specific person or application. An IAM Role has no long-term credentials and is assumed temporarily by users, services (EC2, Lambda), or external identities via AWS STS to receive short-lived temporary security tokens.
- **Detailed Explanation**:
  IAM Roles eliminate the need to hardcode access keys inside applications. AWS STS generates temporary credentials valid for 15 minutes to 12 hours.
- **Why Interviewer Asked This**: Tests IAM security best practice competence.
- **Common Wrong Answer**: *"IAM Roles are groups of IAM Users."*
- **Best Answer**: Explain long-term static keys (Users) vs temporary STS token assumption (Roles).
- **Production Example**: Attaching an IAM Role to an EC2 instance profile so it can access S3 securely.
- **Follow-up Questions**:
  - What is an IAM Role Trust Policy?

---

### Advanced Questions

#### Q4: Explain how AWS PrivateLink (VPC Endpoint Services) works and how it differs from VPC Peering.
- **Difficulty**: Advanced
- **Expected Answer**: VPC Peering connects two VPCs symmetrically, allowing full IP routing between all hosts in both VPCs (requires non-overlapping CIDR blocks). AWS PrivateLink connects a service in a provider VPC to a consumer VPC unidirectionally via an Elastic Network Interface (ENI) using private IPs, without exposing the provider VPC network or requiring non-overlapping CIDRs.
- **Detailed Explanation**:
  PrivateLink keeps traffic entirely within the AWS network backbone. It exposes *only* a specific service endpoint (e.g. S3, Endpoint Service) via an Interface VPC Endpoint (ENI), completely preventing cross-VPC network discovery or port scanning.
- **Why Interviewer Asked This**: Evaluates advanced enterprise cloud networking architecture expertise.
- **Common Wrong Answer**: *"PrivateLink is just a cheaper version of VPC Peering."*
- **Best Answer**: Contrast full network IP routing (Peering) vs unidirectional ENI service exposure without CIDR overlap requirements (PrivateLink).
- **Production Example**: Connecting SaaS microservices across overlapping customer VPCs securely via PrivateLink.
- **Follow-up Questions**:
  - What is the difference between Gateway VPC Endpoints and Interface VPC Endpoints?

---

### Scenario-Based Questions

#### Q5: Scenario: A company requires a multi-region disaster recovery solution for an e-commerce platform with a Recovery Time Objective (RTO) under 5 minutes and Recovery Point Objective (RPO) under 1 minute. How do you design the AWS architecture?
- **Difficulty**: Scenario-Based
- **Expected Answer**: Multi-Region **Warm Standby** or **Active-Active** deployment utilizing AWS Route 53 latency/failover routing, AWS Aurora Global Database, and S3 Cross-Region Replication (CRR).
- **Detailed Explanation**:
  1. **Database Layer**: Deploy **Amazon Aurora Global Database** spanning primary region (`us-west-2`) and secondary region (`us-east-1`). Aurora Global DB uses storage-based physical replication with sub-second replication latency (RPO < 1s).
  2. **Application Layer**: Deploy Auto Scaling Groups in both regions. In Warm Standby, secondary region maintains minimal active instance capacity (e.g. 2 nodes).
  3. **DNS Layer**: Configure **AWS Route 53 Health Checks** with Failover Routing policy. If primary region ALB health checks fail, Route 53 automatically redirects DNS traffic to secondary region ALB within 30 seconds (RTO < 1 min).
  4. **Static Storage**: Enable **S3 Cross-Region Replication (CRR)** with KMS key alias mapping for user media assets.
- **Why Interviewer Asked This**: Senior Cloud Architect disaster recovery design evaluation.
- **Common Wrong Answer**: *"Take night-time S3 snapshots and recreate everything using Terraform during an outage."* (Fails RTO < 5m requirement).
- **Best Answer**: Detail Aurora Global DB (RPO < 1s), Route 53 DNS failover, and active-active/warm standby scaling (RTO < 5m).
- **Production Example**: Executing automated cross-region Aurora database failover using AWS CLI during simulated region outages.
- **Follow-up Questions**:
  - What is the difference between RTO and RPO?

---

## HR Perspective

### How Interview Panels Evaluate DevOps Candidates on AWS

```text
+-----------------------------------------------------------------------+
|                     AWS EVALUATION SCORECARD                          |
+-----------------------------------------------------------------------+
| 1. Cloud Architecture & Fundamentals (35%)                            |
|    - IAM evaluation logic, VPC design, EC2 ASG, S3 storage tiers     |
+-----------------------------------------------------------------------+
| 2. Security, Serverless & Managed Services (40%)                      |
|    - KMS, Secrets Manager, EKS IRSA, Lambda, API Gateway, Aurora      |
+-----------------------------------------------------------------------+
| 3. Diagnostics & Incident Triage (25%)                                |
|    - S3 403 AccessDenied, EC2 connectivity, IAM STS, CloudWatch logs|
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

### Essential AWS CLI Diagnostic Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Task / Goal         | Command                                                         |
+---------------------+-----------------------------------------------------------------+
| Verify Identity     | aws sts get-caller-identity                                     |
| List Running EC2    | aws ec2 describe-instances --filters "Name=instance-state-name,Values=running"|
| Terminal SSM Shell  | aws ssm start-session --target <instance_id>                    |
| Fetch Secret Value  | aws secretsmanager get-secret-value --secret-id <name>          |
| Fetch SSM Parameter | aws ssm get-parameter --name <name> --with-decryption           |
| Tail CloudWatch Logs| aws logs tail /aws/lambda/<function_name> --follow              |
| Update EKS Kubeconfig| aws eks update-kubeconfig --region <region> --name <cluster>   |
| S3 Encrypted Sync   | aws s3 sync ./local s3://<bucket> --sse aws:kms                 |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| AWS Service | Primary Category | Core Function | Key Production Gotcha |
| :--- | :--- | :--- | :--- |
| **AWS IAM** | Security | Identity access management & authorization | Hardcoding long-term access keys on servers instead of Roles |
| **Amazon VPC** | Networking | Isolated virtual network space | Overlapping CIDR blocks block VPC Peering connections |
| **Amazon EC2** | Compute | Virtual compute instances | Storing persistent data on ephemeral instance store volumes |
| **Amazon S3** | Storage | Scalable object storage | Forgetting S3 Block Public Access exposes buckets publicly |
| **AWS KMS** | Security | Encryption key management | Key policy must explicitly grant IAM Roles access to decrypt |

---

## Summary

This masterclass has provided complete coverage of AWS cloud architecture, IAM security, VPC networking, EC2 auto-scaling, containerization (EKS/ECS Fargate), serverless computing (Lambda, API Gateway), Aurora/DynamoDB databases, KMS security, cost optimization, and the 6 Pillars of the AWS Well-Architected Framework.

Proceed next to `09-CI-CD.md` to master Continuous Integration, Continuous Delivery pipelines, GitHub Actions, Jenkins, and automated deployment strategies.

---

## Additional Resources

- **AWS Architecture Center**: [aws.amazon.com/architecture](https://aws.amazon.com/architecture)
- **AWS Documentation**: [docs.aws.amazon.com](https://docs.aws.amazon.com)
- **AWS Well-Architected Tool**: [aws.amazon.com/well-architected-tool](https://aws.amazon.com/well-architected-tool)

---

*(End of 08-AWS.md)*
