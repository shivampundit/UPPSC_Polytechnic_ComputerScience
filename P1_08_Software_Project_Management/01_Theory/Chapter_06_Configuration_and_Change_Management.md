# Chapter 06: Configuration & Change Management

## Objectives
- Manage artifacts, versions, and baselines effectively
- Control changes via formal processes and boards (CCB)
- Integrate SCM with build, release, and DevOps practices

## Theory
### Software Configuration Management (SCM)
- Configuration items (CIs): code, docs, models, test cases
- Versioning: branching strategies (Git-flow, trunk-based), tagging, merging
- Baselines: approved snapshots for reference and control

### Change Management
- Change requests (CRs), impact analysis, approvals via CCB
- Traceability from requirements → code → tests → releases
- Release management: packaging, deployment, rollback, environments

### Tooling & DevOps
- VCS (Git), CI/CD, artifact repositories, feature flags
- Automation: builds, tests, deployments; infrastructure as code

## Key Terms
- CI, Branching, Baseline, Tagging
- Change request, CCB, Traceability
- CI/CD, Feature flags, IaC

## Quick Revision
- Baselines anchor control; branches manage parallel work
- CCB ensures disciplined changes with impact awareness
- DevOps streamlines delivery while maintaining governance

## Advanced Topics

### Branching Strategies
- **Git Flow**: master (production), develop (integration), feature/*, release/*, hotfix/*; structured but heavyweight
- **Trunk-based development**: short-lived feature branches (1-2 days); continuous integration; feature flags for incomplete work
- **GitHub Flow**: main + feature branches; merge via PR with reviews; deploy from main; simpler than Git Flow
- **Release branching**: cut release/* branch; stabilize; backport critical fixes

### Baseline Management
- **Functional baseline**: approved requirements; reference for traceability
- **Allocated baseline**: design allocated to components; configuration item identification
- **Product baseline**: released software; version-tagged; reproduced from build scripts
- **Change request lifecycle**: submit → assess impact → approve/reject → implement → verify → close

### CI/CD Pipeline Deep Dive
- **Stages**: commit → build → unit test → integration test → static analysis → security scan → package → deploy to staging → smoke test → deploy to production
- **Artifacts**: binaries stored in repository (Nexus, Artifactory); immutable; tagged with version + commit SHA
- **Blue-green deployment**: two production environments; switch traffic after validation; rollback = switch back
- **Canary releases**: gradual rollout (5% → 50% → 100%); monitor metrics; auto-rollback on anomalies
- **Feature toggles (flags)**: deploy code disabled; enable per environment/user; A/B testing; decouple deployment from release

### Infrastructure as Code (IaC)
- **Declarative**: Terraform, CloudFormation; define desired state; idempotent
- **Imperative**: Ansible, Chef; scripts to achieve state
- **Version control for infra**: treat infra config like code; review, test, version
- **Immutable infrastructure**: never update servers; replace with new version; reduces configuration drift

### Change Advisory Board (CAB) & ITIL
- **CAB**: review change requests; assess risk/impact; schedule changes; CAB emergency for urgent fixes
- **ITIL Change Management**: Standard, Normal, Emergency change types; RFC (Request For Change)
- **Pre-implementation review (PIR)**: verify change met objectives; lessons learned

### Configuration Audits
- **Physical audit**: verify CI content matches documentation; checksums; reproducible builds
- **Functional audit**: verify software meets requirements; test reports aligned with baseline
