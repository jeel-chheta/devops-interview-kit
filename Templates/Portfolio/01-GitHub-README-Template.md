# Portfolio Template: GitHub Repository README Template

---

# {{PROJECT_TITLE}}

### {{PROJECT_SUBTITLE}}

## Overview
{{PROJECT_OVERVIEW}}

## Architecture
`mermaid
graph TD
    Client[Client Browser] --> ALB[Application Load Balancer]
    ALB --> EKS[AWS EKS Kubernetes Cluster]
    EKS --> DB[(RDS PostgreSQL Primary)]
`

## Tech Stack
- AWS, Terraform, Docker, Kubernetes, GitHub Actions, Prometheus.

## Screenshots
![Architecture Diagram](Assets/screenshots/aws-vpc-subnets-topology.png)

## Features
- Automated IaC provisioning via Terraform modules.

## Challenges
- Resolving state locking deadlocks in DynamoDB.

## Solutions
- Configured GitHub Actions concurrency limits.

## Lessons Learned
- Decouple IaC execution from application deployment pipelines.

## Interview Talking Points
- *"I architected remote state encryption in S3 with DynamoDB distributed state locking."*

## Deployment
`ash
git clone https://github.com/username/repo.git
cd repo && terraform init && terraform apply
`

## Repository Structure
`	ext
.
â”œâ”€â”€ terraform/
â”œâ”€â”€ k8s/
â””â”€â”€ README.md
`

## License
MIT License - see [LICENSE](LICENSE) for details.