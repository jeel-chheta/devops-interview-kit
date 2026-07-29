# Contributing to DevOps Interview Kit (2026 Edition)

---

## Welcome

Thank you for your interest in contributing to the **DevOps Interview Kit**! 

Whether you are fixing a typo, adding a new production outage scenario playbook, clarifying a Kubernetes concept, or submitting a new Mermaid architecture diagram, your contribution helps thousands of DevOps Engineers, Cloud Engineers, Platform Engineers, and Site Reliability Engineers (SREs) prepare for technical interviews and advance their careers.

### Project Mission
Our mission is to build and maintain the world's highest-quality, open, production-oriented technical interview preparation repository for cloud-native engineering. We hold a strict standard: **Zero Marketing / AI Filler**, **Production Operational Realism**, **Complete Executable Code Snippets**, and **Mechanical Technical Depth**.

---

## Ways to Contribute

We welcome community contributions across multiple areas:

1. **Fix Grammar & Formatting**: Fix typos, spelling errors, broken markdown links, or layout alignment issues.
2. **Improve Technical Explanations**: Clarify complex lower-level mechanics (e.g., Linux Cgroups v2, TCP 3-way handshakes, TLS 1.3 key exchanges).
3. **Add New Interview Questions**: Submit real-world technical interview questions and detailed multi-part answers following our standard format.
4. **Enhance Diagrams**: Improve existing Mermaid flowcharts, sequence diagrams, state machines, or contribute new architecture topographies.
5. **Fix & Validate Code Examples**: Test and verify HCL Terraform code, Kubernetes YAML manifests, Dockerfiles, and Shell scripts.
6. **Improve Hands-On Labs**: Update lab steps, prerequisites, cleanup playbooks, or add new production troubleshooting labs.
7. **Improve Documentation**: Expand repository `README.md` guides, cheat sheets, or glossary term definitions.
8. **Report Bugs**: Submit bug reports for inaccurate command flags, broken URLs, or outdated API schemas.
9. **Suggest New Topics**: Propose new engineering domains (e.g. eBPF, Cilium CNI, Karpenter auto-scaling, Backstage IDP).
10. **Refine Markdown Formatting**: Ensure strict GFM (GitHub Flavored Markdown) compliance across all document modules.

---

## Before Contributing

Before submitting a Pull Request (PR), please complete the following preliminary checks:

1. **Search Existing Issues & PRs**: Check the GitHub Issue Tracker and open Pull Requests to ensure your topic or bug is not already being addressed.
2. **Create an Issue First**: For any new feature, new module, or non-trivial change, open an Issue to describe the proposed enhancement.
3. **Discuss Major Architectural Changes**: Get preliminary feedback from maintainers before investing significant time writing extensive documentation changes.

---

## Repository Structure

Understanding the repository directory layout ensures your contribution is placed in the correct location:

```text
DevOps-Interview-Kit/
├── ABOUT.md                                    # Project mission, background & philosophy
├── CHANGELOG.md                                # Semantic version history (v1.0.0, v1.1.0, etc.)
├── CONTRIBUTING.md                             # Contributor guidelines (this document)
├── LICENSE.md                                  # Commercial single-user product license
├── README.md                                   # Master product index & architecture blueprint
├── 01-Interview-Roadmap.md                     # 30-day day-by-day study curriculum & hiring pipeline
├── 02-Linux.md through 11-Security.md          # 10 core technical engineering masterclasses
├── 12-Scenario-Based-Interview.md              # 120 production incident triage playbooks & RCAs
├── Bonus/                                      # Special bonus guides & resource reference libraries
│   ├── AI-Mock-Interview-Prompts.md            # 200 interactive AI system prompts
│   ├── ATS-Resume-Checklist.md                 # 100-point quantitative ATS resume audit scorecard
│   ├── Cheat-Sheets.md                         # Printable 1-2 page CLI command reference tables
│   ├── Cover-Letter-Templates.md               # 15 customized cover letter templates
│   ├── DevOps-Glossary.md                      # 1,000+ technical terms dictionary
│   ├── Diagrams-Masterclass.md                 # 18-domain Mermaid architecture masterclass
│   ├── Flashcards.md                           # 1,000+ technical flashcards with memory tricks
│   ├── Hands-On-Labs.md                        # 10 complete production labs (15-part schema)
│   ├── Icon-Specification-Guide.md             # 27 vector SVG icon specifications
│   ├── Image-Generation-Guide.md               # 200 AI graphic generation prompts
│   ├── Interview-Preparation-Plan-30-Days.md   # 30-day study execution regimen
│   ├── Learning-Resources.md                   # 500+ curated books, courses, and platforms
│   ├── LinkedIn-Optimization-Checklist.md      # LinkedIn Recruiter search optimization guide
│   ├── Resume-Template.md                      # 8 ATS resume templates & Google XYZ formula
│   └── Screenshot-Guide.md                     # 150 production screenshot specifications
├── Diagrams/                                   # 150 standalone Markdown Mermaid diagram files
│   ├── 001-Linux-Kernel-Space-User-Space.md
│   └── ... (149 additional diagram files)
└── Templates/                                  # Editable Markdown candidate application templates
    ├── Cover-Letter/                           # 25 editable cover letter files
    ├── LinkedIn/                               # 5 standalone LinkedIn template suite files
    ├── Portfolio/                              # 9 standalone portfolio & README files
    └── Resume/                                 # 10 standalone ATS resume files
```

---

## Branch Strategy

We follow a clean feature-branch Git workflow:

- `main`: Production-ready branch containing stable documentation modules. Direct pushes to `main` are restricted.
- `feature/<short-description>`: Dedicated branch for adding new modules, labs, or major content sections (e.g. `feature/ebpf-observability-guide`).
- `bugfix/<short-description>`: Dedicated branch for fixing typos, incorrect commands, or broken code snippets (e.g. `bugfix/k8s-ingress-yaml-fix`).
- `docs/<short-description>`: Dedicated branch for updating documentation formatting, cheat sheets, or index files (e.g. `docs/update-readme-matrix`).

---

## Commit Message Convention

We enforce the **Conventional Commits** standard to maintain clean repository history:

### Allowed Types
- `feat:` A new technical section, module, or lab exercise.
- `fix:` A bug fix, corrected CLI flag, or YAML/HCL syntax fix.
- `docs:` Documentation-only changes (formatting, typos, README updates).
- `refactor:` Restructuring text or reorganizing Markdown sections without changing technical content.
- `style:` Formatting changes (spaces, line wrapping, table alignment) with no content impact.
- `test:` Adding or updating verification tests or CLI validation scripts.
- `chore:` Maintenance tasks, file renames, or repository cleanup.

### Commit Examples
```bash
git commit -m "feat(k8s): add Karpenter auto-scaling architecture section to 06-Kubernetes.md"
git commit -m "fix(terraform): update DynamoDB state lock attribute schema in 07-Terraform.md"
git commit -m "docs(readme): update master index table of contents"
```

---

## Pull Request Process

Follow these steps to submit your Pull Request:

1. **Fork the Repository**: Create a personal fork of the repository on GitHub.
2. **Clone Locally**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/DevOps-Interview-Kit.git
   cd DevOps-Interview-Kit
   ```
3. **Create a Feature/Bugfix Branch**:
   ```bash
   git checkout -b feature/add-ebpf-guide
   ```
4. **Make Your Changes**: Edit the relevant Markdown files adhering to our technical writing guidelines.
5. **Verify Locally**: Test code blocks, YAML manifests, HCL code, and Mermaid diagrams to ensure clean execution.
6. **Commit Changes**:
   ```bash
   git commit -m "feat(security): add Falco eBPF threat detection playbook"
   ```
7. **Push to Your Fork**:
   ```bash
   git push origin feature/add-ebpf-guide
   ```
8. **Open a Pull Request**: Submit your PR against the `main` branch of the official repository. Provide a clear description of changes in the PR template.

---

## Markdown Style Guide

To maintain visual consistency across all 235+ Markdown files, adhere strictly to these GFM formatting rules:

- **Headings**: Use ATX-style headings (`#`, `##`, `###`). Include a line space before and after every heading.
- **Lists**: Use hyphens (`-`) for unordered lists and numbers (`1.`) for sequential steps.
- **Tables**: Align table pipes (`|`) neatly. Use standard header dividers (`| :--- | :--- |`).
- **Code Blocks**: Always specify the language identifier for fenced code blocks (e.g. ````bash ````, ````yaml ````, ````hcl ````, ````json ````, ````python ````).
- **Images**: Use standard Markdown image syntax with WCAG Alt text: `![Alt Text](Assets/screenshots/filename.png)`.
- **Mermaid Diagrams**: Wrap native Mermaid code in fenced ````mermaid ```` blocks. Enclose labels containing special characters in double quotes (`Node["Label (Info)"]`).

---

## Technical Writing Guidelines

Maintain the high-quality commercial standards of this product by following these rules:

1. **Simple, Professional English**: Use clear, direct, technical language. Avoid overly complex jargon without explanation.
2. **Interview-Focused**: Connect theoretical concepts directly to real-world interview questions and STAR scenario answers.
3. **Production-Ready Code**: Every HCL snippet, YAML manifest, and Bash script MUST be complete, valid, non-truncated, and executable.
4. **Zero AI-Generated Filler**: Avoid superficial fluff, generic marketing statements, or repetitive placeholder text.
5. **Explain Mechanics Clearly**: Always detail *WHY* a component fails and *HOW* lower-level systems interact under the hood.

---

## Issue Templates

When opening an Issue on GitHub, please use one of our standard issue formats:

### 1. Bug Report Template
```markdown
**Describe the Bug**
A clear and concise description of what the bug is (e.g. incorrect command flag, broken URL, broken YAML syntax).

**Location**
- File Path: [e.g. 06-Kubernetes.md]
- Line Number / Section: [e.g. Section 14 Configuration Examples]

**Expected Behavior**
What the code or text should state.

**Actual Behavior**
What the code or text currently states.
```

### 2. Feature Request Template
```markdown
**Proposed Feature / Topic**
A clear description of the new technical domain, lab exercise, or module.

**Value Proposition**
Why should this be added to the DevOps Interview Kit? How will it help candidates in interviews?

**Suggested Location**
[e.g. Bonus/Hands-On-Labs.md or a new standalone guide]
```

### 3. Documentation Improvement Template
```markdown
**Section to Improve**
- File Path: [e.g. 03-Networking.md]

**Proposed Improvement**
Explain how the explanation, diagram, or table can be improved for better readability.
```

---

## Code of Conduct Reference

We are committed to providing a welcoming, inclusive, and professional environment for all contributors.

- **Be Respectful**: Treat fellow contributors, reviewers, and maintainers with respect and courtesy.
- **Provide Constructive Feedback**: Offer helpful, technical, and constructive feedback during code and documentation reviews.
- **Maintain High Standards**: Focus on technical accuracy, clarity, and community value.

For questions regarding conduct or reporting concerns, please contact the maintainers at `support@devopsinterviewkit.com`.

---

## Thank You

Thank you for contributing to the **DevOps Interview Kit**! Your efforts empower candidates worldwide to master production cloud engineering and achieve their career goals.

**Happy Contributing & Keep Automating!**

*— The DevOps Interview Kit Maintainers*

---

*(End of CONTRIBUTING.md)*
