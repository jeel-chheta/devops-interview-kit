# Support Guide - DevOps Interview Kit

---

## Getting Help

Welcome to the support guide for the **DevOps Interview Kit (2026 Edition)**! 

Whether you are studying for an upcoming technical interview, executing a hands-on production lab, customizing an ATS resume template, or troubleshooting a local terminal command, this guide explains how to get help, find documentation, report issues, and engage with our engineering community.

---

## Documentation

Before seeking external support, we strongly recommend checking our comprehensive documentation library inside this repository:

- **Master Index & Architecture Blueprint**: [README.md](README.md)
- **Product Overview & Mission**: [ABOUT.md](ABOUT.md)
- **30-Day Study Roadmap**: [01-Interview-Roadmap.md](01-Interview-Roadmap.md) & [Bonus/Interview-Preparation-Plan-30-Days.md](Bonus/Interview-Preparation-Plan-30-Days.md)
- **120 Production Outage Scenario Playbooks**: [12-Scenario-Based-Interview.md](12-Scenario-Based-Interview.md)
- **Hands-On Production Labs Manual**: [Bonus/Hands-On-Labs.md](Bonus/Hands-On-Labs.md)
- **1,000+ Technical Terms Dictionary**: [Bonus/DevOps-Glossary.md](Bonus/DevOps-Glossary.md)
- **Printable Command Cheat Sheets**: [Bonus/Cheat-Sheets.md](Bonus/Cheat-Sheets.md)
- **150 Standalone Architecture Diagrams**: [Bonus/Diagrams-Masterclass.md](Bonus/Diagrams-Masterclass.md) & [Diagrams/](Diagrams/)

---

## GitHub Issues

We use GitHub Issues to track bug reports, documentation errors, broken code snippets, and feature enhancement requests.

- **Open a Bug Report**: Report an inaccurate command flag, broken URL link, or invalid YAML/HCL code block.
- **Request a Feature / Topic**: Propose a new engineering topic, cloud provider module, or lab exercise.
- **Improve Documentation**: Suggest clarifications, structural updates, or formatting fixes.

*Note: Please do not open GitHub Issues for personal career coaching or general study questions. Use GitHub Discussions for community Q&A.*

---

## Frequently Asked Questions

### Q1: Is this repository suitable for complete freshers with 0 years of experience?
**Answer**: Yes! The kit includes dedicated entry-level tracks, foundational Linux/Networking guides, 10 ATS resume templates tailored for fresh graduates, and a 30-day day-by-day study roadmap.

### Q2: Do I need a paid AWS account to complete the hands-on production labs?
**Answer**: No. Over 90% of the hands-on lab exercises in `Bonus/Hands-On-Labs.md` are designed to run locally using free tools: **Docker Desktop**, **Minikube**, **Kind**, **LocalStack** (AWS local emulator), and **Terraform**.

### Q3: How do I report a typo or broken code snippet?
**Answer**: Open a GitHub Issue using our Bug Report template, or submit a Pull Request following our [CONTRIBUTING.md](CONTRIBUTING.md) guidelines.

---

## Feature Requests

If you would like to request new topics, additional scenario outage playbooks, or expanded cloud infrastructure guides (e.g. Azure, GCP, eBPF, Cilium CNI, Backstage IDP):

1. Search existing GitHub Issues to check if the feature has already been requested.
2. Open a new issue using the **Feature Request** label.
3. Clearly detail the value proposition and explain how the requested topic will help candidates pass technical interviews.

---

## Bug Reports

If you discover a technical error (e.g., an invalid HCL syntax block in `07-Terraform.md` or a broken command flag in `02-Linux.md`):

1. Check existing issues to see if the bug has been logged.
2. Follow our [Reporting Technical Problems](#reporting-technical-problems) checklist below.
3. Submit a GitHub Issue with full details so maintainers can reproduce and resolve the error promptly.

---

## Discussions

For open-ended Q&A, study groups, career advice, and community discussion, use **GitHub Discussions**:

- **General Q&A**: Ask technical questions regarding Linux, Kubernetes, Terraform, or AWS mechanics.
- **Interview Debriefs**: Share non-confidential feedback and experiences from your recent technical interview rounds.
- **Resume Reviews**: Seek community feedback on your customized ATS resume files.
- **Study Groups**: Connect with fellow candidates preparing for CKA, AWS SAA, or RHCSA certifications.

---

## Contact

If you require direct support regarding commercial licensing, bulk enterprise access, or confidential inquiries:

- **Technical Support Email**: `support@devopsinterviewkit.com`
- **Conduct & Abuse Reporting**: `conduct@devopsinterviewkit.com`
- **Maintainers Team**: `maintainers@devopsinterviewkit.com`
- **Official Website**: `https://devopsinterviewkit.com`

---

## Community Support

Our global community of candidates, SREs, DevOps engineers, and mentors help each other succeed. Join our official community spaces:

- **GitHub Discussions**: Community Q&A & Resume Reviews
- **Community Forum**: `https://community.devopsinterviewkit.com`
- **Discord Server**: Dedicated channels for `#linux`, `#kubernetes`, `#terraform`, `#aws`, and `#mock-interviews`

---

## Response Expectations

Maintainers and community reviewers manage this repository according to the following service SLA targets:

```text
+-----------------------------------------------------------------------+
|                    MAINTAINER RESPONSE EXPECTATIONS                   |
+-----------------------------------------------------------------------+
| Critical Security / License Inquiries ──> 24 - 48 Hours               |
| Bug Reports & PR Reviews               ──> 2 - 4 Business Days         |
| Feature Requests & General Discussions ──> 5 - 7 Business Days         |
+-----------------------------------------------------------------------+
```

---

## Before Opening an Issue

Please complete this verification checklist before opening a new issue:

- [ ] I have searched existing GitHub Issues and Discussions to ensure this is not a duplicate.
- [ ] I have read [README.md](README.md) and relevant documentation files.
- [ ] I am using the latest version of the repository (`main` branch).
- [ ] I have verified the issue locally in my terminal environment.
- [ ] I have prepared clear, non-confidential reproduction steps.

---

## Reporting Technical Problems

When submitting a technical bug report, please include the following required information to help maintainers diagnose the issue quickly:

### Information Required
1. **Operating System**: (e.g., Ubuntu 22.04 LTS, macOS Sonoma 14.2, Windows 11 WSL2)
2. **Markdown / Terminal Version**: (e.g., VS Code GFM Viewer, GitHub Web Viewer, PowerShell 7.4)
3. **Target File Path**: (e.g., `06-Kubernetes.md`, line 142)
4. **Steps to Reproduce**:
   ```bash
   # Step 1: Copy command from guide
   kubectl apply -f broken-manifest.yaml
   # Step 2: Observe error output
   ```
5. **Expected Result**: Description of what the command or documentation should output.
6. **Actual Result**: Un-truncated error message output from your terminal.
7. **Screenshots**: (Optional) Visual screenshot evidence following our [Bonus/Screenshot-Guide.md](Bonus/Screenshot-Guide.md) guidelines.

---

## Contribution Links

Ready to help improve the DevOps Interview Kit?

- **Contributor Guidelines**: Read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting code or text.
- **Code of Conduct**: Review [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community behavior standards.
- **Changelog**: View release history in [CHANGELOG.md](CHANGELOG.md).
- **Product License**: View commercial license terms in [LICENSE.md](LICENSE.md).

---

*(End of SUPPORT.md)*
