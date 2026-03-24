# Chapter 6: Configuration and Change Management

## Software Configuration Management (SCM)

SCM is the discipline of identifying, organizing, and controlling modifications to the software being built. It ensures integrity and traceability of all work products throughout the life cycle.

### Configuration Items (CIs)

A configuration item is any artifact placed under configuration control:

| CI Category | Examples |
|---|---|
| Plans | Project plan, SQA plan, SCM plan, test plan |
| Specifications | SRS, SDD, interface specification |
| Source code | All source files, scripts, build files |
| Executables | Compiled binaries, libraries, packages |
| Test artifacts | Test cases, test data, test reports |
| User documentation | User manual, installation guide, release notes |
| Tools and environments | Compiler versions, IDE configs, CI/CD pipelines |

---

## Four Core SCM Activities

### 1. Configuration Identification

Identify and uniquely name all CIs. Establish naming conventions and hierarchies.

```
Project
├── Plans
│   ├── PROJ-PLAN-001-v2.1
│   └── PROJ-SQA-001-v1.0
├── Specifications
│   ├── PROJ-SRS-001-v3.0
│   └── PROJ-SDD-001-v2.0
├── Source Code
│   ├── PROJ-SRC-MODULE-A-v4.2
│   └── PROJ-SRC-MODULE-B-v3.1
└── Test
    ├── PROJ-TEST-UNIT-001-v2.0
    └── PROJ-TEST-SYS-001-v1.1
```

### 2. Configuration Control (Change Control)

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│ Change       │────→│ Impact Analysis  │────→│ CCB Review   │
│ Request (CR) │     │ - Schedule impact│     │ - Approve    │
│              │     │ - Cost impact    │     │ - Defer      │
│ Who, What,   │     │ - Technical risk │     │ - Reject     │
│ Why          │     │ - Quality impact │     │              │
└──────────────┘     └──────────────────┘     └──────┬───────┘
                                                      │ Approved
                                               ┌──────▼───────┐
                                               │ Implement     │
                                               │ - Modify code │
                                               │ - Update docs │
                                               │ - Test change │
                                               │ - Update CI   │
                                               └──────┬───────┘
                                               ┌──────▼───────┐
                                               │ Verify &      │
                                               │ Close CR      │
                                               └──────────────┘
```

### Change Control Board (CCB)

| Role | Responsibility |
|---|---|
| Project Manager | Schedule and resource impact assessment |
| Technical Lead | Technical feasibility and approach |
| QA Representative | Quality and testing impact |
| Customer Representative | Business value and priority |
| Configuration Manager | CI identification and tracking |

### 3. Configuration Status Accounting

Record and report the status of all CIs and change requests:

| Report | Content |
|---|---|
| CI status | Current version, location, approval status |
| Change request log | All CRs with status (open, approved, implemented, closed) |
| Baseline differences | What changed between baselines |
| Build reports | Which CI versions in each build |
| Release notes | Changes included in each release |

### 4. Configuration Audit

| Audit Type | Question | Activities |
|---|---|---|
| **Functional Configuration Audit (FCA)** | Does the software meet its functional requirements? | Verify all requirements tested and passed |
| **Physical Configuration Audit (PCA)** | Does the documentation reflect what was actually built? | Compare SDD, user manual against actual code |

---

## Baselines

A baseline is an approved, formally reviewed set of CIs at a specific point in time. Changes after baselining require formal change control.

| Baseline | Established After | Contents |
|---|---|---|
| **Functional** | Requirements review | Approved SRS |
| **Allocated** | Design review | Approved SDD, interface specs |
| **Developmental** | During coding | Code modules at integration points |
| **Product** | Acceptance testing | All deliverable items: code, docs, data |

```
Timeline:
Requirements ──→ Design ──→ Code ──→ Test ──→ Delivery
     │              │          │         │         │
  Functional    Allocated  Development  Product  Product
  Baseline      Baseline   (multiple)  Baseline  Release
```

---

## Version Control

### Concepts

| Concept | Description |
|---|---|
| Trunk/Main | Primary development line |
| Branch | Parallel development line |
| Tag | Named snapshot (e.g., v1.0.0) |
| Commit | Atomic set of changes |
| Merge | Combine changes from branches |
| Conflict | Overlapping changes requiring manual resolution |

### Version Numbering (Semantic Versioning)

```
MAJOR.MINOR.PATCH

MAJOR: Breaking changes (incompatible API changes)
MINOR: New features (backward compatible)
PATCH: Bug fixes (backward compatible)

Examples: 1.0.0 → 1.0.1 (patch) → 1.1.0 (feature) → 2.0.0 (breaking change)
```

### Branching Models

| Model | Description | Suited For |
|---|---|---|
| **Git Flow** | main/develop/feature/release/hotfix branches | Versioned releases |
| **GitHub Flow** | Main + short-lived feature branches with PRs | Continuous delivery |
| **Trunk-Based** | All work on main; short-lived branches (< 1 day) | Rapid integration, CI/CD |
| **Release branches** | Branch per release for maintenance | Multiple supported versions |

---

## Build Management

### Build Process

```
Source Code → Compile → Link → Package → Deploy
    │                              │
    ├── Dependencies               ├── Configuration
    ├── Build scripts              ├── Database scripts
    └── Version info               └── Release notes
```

### CI/CD Pipeline

```
Commit → Build → Unit Test → Integration Test → Deploy to Staging → Deploy to Production
                                                        │
                                                 Manual approval gate
```

| Practice | Description |
|---|---|
| Continuous Integration | Merge to main frequently; automated build + test |
| Continuous Delivery | Automated pipeline to staging; manual promotion to production |
| Continuous Deployment | Fully automated pipeline including production deployment |

---

## Release Management

### Release Planning

| Component | Description |
|---|---|
| Release scope | Features and fixes included |
| Release criteria | Quality gates that must be passed |
| Rollback plan | Steps to revert if release fails |
| Communication plan | Notify users, update documentation |
| Training materials | User guides for new features |

### Release Checklist (typical)

| Step | Verified |
|---|---|
| All planned features implemented | □ |
| All critical/major defects resolved | □ |
| Test coverage meets threshold | □ |
| Performance benchmarks met | □ |
| Documentation updated | □ |
| Release notes prepared | □ |
| Deployment procedure tested | □ |
| Rollback procedure tested | □ |
| Stakeholder approval obtained | □ |
