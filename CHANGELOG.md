# Changelog

All notable changes to the **DevOps Interview Kit (2026 Edition)** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Planned
- Interactive web-based flashcard interface with spaced repetition (Anki integration).
- Additional hands-on labs covering Service Mesh architectures (Istio & Linkerd).
- Expanded cloud modules for Microsoft Azure (AZ-104/AZ-400) and Google Cloud Platform (GCP PCA).

---

## [v2.0.0] - 2026-12-01 (Future Major Release)

### Added
- **AI Interactive Bot Integration**: Native integration with local LLM runtimes (Ollama, LM Studio) for offline voice-based mock technical interviews.
- **Platform Engineering Masterclass**: Advanced modules covering Internal Developer Platforms (IDP), Backstage portal orchestration, and Crossplane infrastructure composition.
- **Advanced SRE Reliability Engineering**: Chaos engineering simulations with Chaos Mesh, eBPF kernel tracing with Inspektor Gadget, and automated SLO error budget burn rate alerting.
- **Multi-Cloud Architecture Design**: Enterprise multi-cloud networking patterns (Transit Gateway peering across AWS, Azure ExpressRoute, and GCP Cloud Interconnect).

---

## [v1.1.0] - 2026-06-15 (Planned Minor Release)

### Added
- **OpenTofu & Terraform 1.7+ Features**: Expanded IaC modules covering OpenTofu migration and Terraform test frameworks (`terraform test`).
- **Kubernetes 1.30+ Updates**: Updated Pod Security Admission rules, Structured Parameters for Dynamic Resource Allocation (DRA), and Cel validation rules.
- **Additional Scenario Outages**: 20 new production incident troubleshooting playbooks covering Redis cluster split-brain scenarios and Kafka consumer group lag spikes.
- **Extended PromQL Library**: 50 additional production PromQL recording rules and Grafana Loki log filtering queries.

---

## [v1.0.0] - 2026-01-15 (Initial Commercial Release)

### Added
- **00-Master Index (`README.md`)**: Complete repository directory, 28-section standard overview, environment validation script (`setup_environment.sh`), and repository orientation.
- **01-Interview-Roadmap (`01-Interview-Roadmap.md`)**: 30-day study curriculum, 4-phase technical hiring pipeline, Python progress tracker CLI (`track_progress.py`), GitHub Actions CI validation workflow, and scenario prep.
- **02-Linux Masterclass (`02-Linux.md`)**: Enterprise Linux administration, kernel space vs user space, process state machine, virtual memory, OOM killer mechanics, LVM storage management, 100+ CLI commands, production Systemd/Sysctl configs, and 150+ interview questions.
- **03-Networking Masterclass (`03-Networking.md`)**: OSI 7-Layer & TCP/IP 4-Layer models, packet encapsulation, CIDR subnetting math, DNS hierarchy, HTTP/HTTPS & TLS 1.3, Layer 4/7 load balancers, firewalls (`iptables`, security groups), AWS VPC cloud networking, and 150+ interview questions.
- **04-Git Masterclass (`04-Git.md`)**: DVCS vs CVCS, Git internals (`.git` object database), 3 trees of Git, Fast-Forward vs 3-Way merges, interactive rebasing (`git rebase -i`), history recovery via `git reflog`, pre-commit secret scanning, GitOps with ArgoCD, and 120+ interview questions.
- **05-Docker Masterclass (`05-Docker.md`)**: Container virtualization, Docker engine architecture (`dockerd` -> `containerd` -> `runc`), Linux isolation primitives (`Namespaces`, `Cgroups v2`, `OverlayFS`), multi-stage Dockerfile optimization (1GB -> 15MB Distroless), networking drivers, volumes, Docker Compose stack, Trivy scanning, Buildx multi-platform builds, and 180+ interview questions.
- **06-Kubernetes Masterclass (`06-Kubernetes.md`)**: Control plane architecture (`etcd`, `apiserver`, `scheduler`, `controllers`) & worker node daemons (`kubelet`, `kube-proxy`, CRI), API primitives, CNI plugins, CoreDNS, Ingress Controllers, Storage (CSI, PV/PVC), Security (RBAC, PSA, IRSA), Auto-scaling (HPA, Karpenter), Helm, and 250+ interview questions.
- **07-Terraform Masterclass (`07-Terraform.md`)**: Declarative IaC, Terraform architecture, HCL2 syntax, remote state encryption (S3) and distributed state locking (DynamoDB), reusable modular design, lifecycle rules, import blocks, GitHub Actions CI security auditing (`Checkov`/`tfsec`), and 180+ interview questions.
- **08-AWS Cloud Masterclass (`08-AWS.md`)**: Global infrastructure, IAM evaluation logic, EC2 ASG, S3 storage tiers, RDS Aurora Global DB, VPC networking, EKS IRSA, serverless (Lambda, API Gateway), KMS encryption, cost optimization, disaster recovery, 6 Pillars of Well-Architected Framework, and 300+ interview questions.
- **09-CI/CD Automation Masterclass (`09-CI-CD.md`)**: CI/CD/CDelivery spectrum, progressive deployment strategies (Rolling, Blue/Green, Canary), GitHub Actions workflows, Jenkins Declarative pipelines, GitLab CI, DevSecOps scanning (`SonarQube`, `Trivy`, `Snyk`, `Gitleaks`), GitOps pull delivery with ArgoCD, and 220+ interview questions.
- **10-Monitoring & SRE Masterclass (`10-Monitoring.md`)**: Observability vs Monitoring, 3 Pillars (Metrics, Logs, Traces), 4 Golden Signals, RED/USE methods, Prometheus pull TSDB, PromQL vector math, Grafana, Alertmanager routing, Grafana Loki/Promtail logging, OpenTelemetry tracing, SRE reliability engineering (SLI/SLO/SLA, Error Budgets), and 180+ interview questions.
- **11-DevSecOps & Security Masterclass (`11-Security.md`)**: DevSecOps Shift-Left philosophy, STRIDE threat modeling, Linux OS hardening (SELinux, AppArmor, Fail2Ban, Auditd), HashiCorp Vault dynamic secrets, container security (Rootless, Distroless, Cosign signing), Kubernetes cluster hardening (PSA, Kyverno, Falco eBPF), SBOM supply chain security, compliance (SOC 2, ISO 27001, PCI DSS), and 220+ interview questions.
- **12-Scenario-Based Outage Masterclass (`12-Scenario-Based-Interview.md`)**: FAANG-level 2:00 AM production outage triage masterclass covering 10 core domains (Linux I/O wait, K8s Exit 137 OOMKilled, AWS Lambda connection timeouts, Git force-push reflog recovery, Terraform state locks, S3 403 Access Denied), complete RCA templates, and 250+ follow-up questions.
- **Bonus: Resume Masterclass (`Bonus/Resume-Template.md`)**: ATS parsing mechanics, single-column formatting, Google XYZ formula, 8 role-specific resume templates, 30 enterprise project descriptions, 300+ ATS keywords, and a 20-point quality audit checklist.
- **Bonus: Cover Letter Suite (`Bonus/Cover-Letter-Templates.md`)**: 15 customized cover letter templates with placeholders, 10 outreach email templates, 10 LinkedIn InMail scripts, Python generator script (`generate_outreach.py`), and salary negotiation playbooks.
- **Bonus: LinkedIn SEO Guide (`Bonus/LinkedIn-Optimization-Checklist.md`)**: LinkedIn Recruiter search indexing & ranking signals, 20 headline templates, 15 complete About section templates, 30 featured project showcases, 300+ indexed keywords, 30-day technical content calendar, Python keyword density audit tool (`audit_linkedin.py`), and Open-to-Work configurations.
- **Bonus: AI Prompt Library (`Bonus/AI-Mock-Interview-Prompts.md`)**: 200 interactive AI system prompts for ChatGPT, Claude 3.5, Gemini 1.5, Grok, and DeepSeek-R1 across 17 technical/career domains, 11 interview round types, automated code/manifest reviewers, 1-to-10 SRE evaluation rubrics, and Python CLI prompt helper (`ai_interview_helper.py`).
- **Bonus: Flashcard Collection (`Bonus/Flashcards.md`)**: 1,000+ high-retention technical flashcards following a 6-part structure across 10 core domains, 300+ memory tricks & mnemonics, special fast-track command/port registries, comparison tables, and interactive Python CLI trainer (`flashcard_cli.py`).
- **Bonus: Printable Cheat Sheets (`Bonus/Cheat-Sheets.md`)**: Printable 1-to-2 page cheat sheets across 10 core pillars, 500+ production CLI commands (`kubectl`, `docker`, `terraform`, `aws`, `git`, `ss`, `systemctl`), 100+ cross-domain comparison matrices, 200+ memory tricks, and terminal CLI search engine (`cheatsheet_cli.py`).
- **Bonus: Hands-On Production Labs (`Bonus/Hands-On-Labs.md`)**: Practical lab manual featuring 10 complete enterprise production labs following a 15-part standard (LVM expansion, Distroless Docker + Trivy, Vault dynamic secrets, K8s Ingress + Cert-Manager SSL, AWS VPC Terraform, Prometheus/Loki observability stack), bash verification script (`run_all_labs.sh`), teardown playbooks, and troubleshooting guides.
- **Bonus: 30-Day Preparation Plan (`Bonus/Interview-Preparation-Plan-30-Days.md`)**: Structured 30-day day-by-day roadmap (Days 1–30) featuring 10 daily execution components, 4 weekly enterprise projects, weekly mock tests/interviews, final 100 top questions, 50 scenario playbooks, and interactive Python progress tracker CLI (`track_30days.py`).
- **Bonus: ATS Resume Checklist (`Bonus/ATS-Resume-Checklist.md`)**: ATS parser mechanics vs recruiter screens, 100-point quantitative ATS scoring matrix, 50-point comprehensive audit checklist, 500+ recruiter-indexed keywords across 18 domains, single-column formatting rules, and Python ATS scorecard CLI (`audit_ats_resume.py`).
- **Bonus: DevOps Technical Glossary (`Bonus/DevOps-Glossary.md`)**: Comprehensive technical dictionary containing 1,000+ terms across 21 core domains adhering to a 6-part structure, terminal CLI lookup script (`lookup_glossary.py`), and quick reference tables.
- **Bonus: Learning Resources Guide (`Bonus/Learning-Resources.md`)**: 500+ curated resources, official documentation hubs, must-read technical books (*Google SRE Book*, *Designing Data-Intensive Applications*), interactive lab platforms (Killercoda, SadServers), certification roadmaps (AWS SAA, CKA, Terraform Associate, RHCSA), company engineering blogs, podcasts, open-source contribution roadmaps, and Python resource lookup tool (`verify_resources.py`).
- **Commercial License (`LICENSE.md`)**: Complete legal commercial digital product license agreement for single-user distribution across digital platforms.

---

*(End of CHANGELOG.md)*
