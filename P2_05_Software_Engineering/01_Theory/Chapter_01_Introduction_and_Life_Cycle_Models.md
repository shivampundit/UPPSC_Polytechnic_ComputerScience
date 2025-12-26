# Chapter 01: Introduction and Life Cycle Models

## Objectives
- Define software engineering and its goals (quality, cost, schedule).
- Compare life-cycle models: Waterfall, V‑Model, Incremental, Iterative, Spiral, Agile.

## Theory

### Software Engineering Overview
- Disciplined approach to developing, operating, and maintaining software.
- Emphasizes process, methods, tools, and management to ensure quality.

### SDLC Models
- Waterfall: linear phases (Req → Design → Implement → Test → Deploy → Maintain); pros: clear stages; cons: inflexible to change.
- V‑Model: verification/validation mapping; unit/integration/system/UAT aligned with design artifacts.
- Incremental: deliver in increments; partial functionality early; manage risk and feedback.
- Iterative: refine through cycles; rework based on feedback.
- Spiral: risk-driven loops (plan → identify risks → develop → evaluate); suits high-risk projects.
- Agile (Scrum/Kanban): iterative, customer collaboration, responding to change; artifacts: backlog, sprints, standups, retrospectives.

### Process Activities
- Requirements, Design, Implementation, Testing, Deployment, Maintenance; plus support processes (configuration, QA, project management).

## Key Terms
- SDLC, Waterfall, V‑Model, Incremental, Iterative, Spiral, Agile, Risk.

## Quick Revision
- Waterfall strict; Agile adaptive.
- Spiral focuses on risk; V‑Model ties tests to design.

## Advanced Topics

### DevOps and CI/CD
- **DevOps:** Culture and practices bridging development and operations; emphasizes automation, collaboration, monitoring.
- **CI/CD Pipelines:** Continuous Integration (automated builds/tests), Continuous Delivery/Deployment (automated release to production).
- **Tools:** Jenkins, GitLab CI, GitHub Actions, CircleCI, Travis CI.
- **Benefits:** Faster feedback, reduced deployment risk, higher quality.

### Modern SDLC Practices
- **Lean Software Development:** Eliminate waste, amplify learning, decide late, deliver fast, empower teams.
- **Kanban:** Visual workflow management; limit work-in-progress (WIP), optimize flow.
- **Scrum:** Time-boxed sprints (1-4 weeks), roles (Product Owner, Scrum Master, Dev Team), ceremonies (planning, daily standup, review, retrospective).
- **SAFe (Scaled Agile Framework):** Agile at enterprise scale; multiple teams, alignment, coordination.

### Hybrid and Adaptive Models
- **DevSecOps:** Integrate security into DevOps pipeline; shift-left security testing.
- **Site Reliability Engineering (SRE):** Apply software engineering to operations; error budgets, SLOs/SLIs.
- **Microservices Architecture:** Decompose monolithic applications; independent deployment, scaling, technology choices.

### SDLC Automation and Tooling
- **Infrastructure as Code (IaC):** Terraform, Ansible, Kubernetes for reproducible infrastructure.
- **Automated Testing:** Unit, integration, E2E, performance tests in CI pipeline.
- **Monitoring & Observability:** Prometheus, Grafana, ELK stack for production visibility.

### Risk Management in Modern SDLC
- **Chaos Engineering:** Deliberately inject failures to test system resilience (Netflix Chaos Monkey).
- **Feature Flags:** Gradually roll out features; decouple deployment from release.
- **Canary Deployments:** Release to subset of users first; monitor before full rollout.
