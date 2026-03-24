# Chapter 6: Software Quality Assurance and IEEE Standards

## Software Quality

Software quality is the degree to which a software product meets stated requirements, user expectations, and implicit professional standards.

### McCall's Quality Model (1977)

Organizes quality factors into three categories:

```
┌──────────────────────────────────────────────────────────┐
│                    McCall's Quality Factors                │
├──────────────────┬──────────────────┬────────────────────┤
│ Product Operation│ Product Revision │ Product Transition │
│ (using it)       │ (changing it)    │ (moving it)        │
├──────────────────┼──────────────────┼────────────────────┤
│ Correctness      │ Maintainability  │ Portability        │
│ Reliability      │ Flexibility      │ Reusability        │
│ Efficiency       │ Testability      │ Interoperability   │
│ Integrity        │                  │                    │
│ Usability        │                  │                    │
└──────────────────┴──────────────────┴────────────────────┘
```

### ISO/IEC 25010 Quality Model (SQuaRE)

Replaced ISO 9126. Defines eight quality characteristics:

| Characteristic | Sub-characteristics |
|---|---|
| **Functional Suitability** | Completeness, correctness, appropriateness |
| **Performance Efficiency** | Time behavior, resource utilization, capacity |
| **Compatibility** | Co-existence, interoperability |
| **Usability** | Learnability, operability, user error protection, aesthetics, accessibility |
| **Reliability** | Maturity, availability, fault tolerance, recoverability |
| **Security** | Confidentiality, integrity, non-repudiation, accountability, authenticity |
| **Maintainability** | Modularity, reusability, analysability, modifiability, testability |
| **Portability** | Adaptability, installability, replaceability |

---

## Software Quality Assurance (SQA)

SQA is a planned and systematic approach to ensuring that defined standards, processes, and procedures are followed throughout the software life cycle.

### SQA vs. Testing

| Aspect | SQA | Testing |
|---|---|---|
| Focus | Process quality | Product quality |
| Approach | Preventive — ensure defects aren't introduced | Detective — find existing defects |
| Scope | Entire life cycle | Coding and post-coding phases |
| Activities | Audits, reviews, process monitoring, training | Test design, execution, reporting |
| Goal | Process compliance and improvement | Defect detection |

### SQA Activities

| Activity | Description | Timing |
|---|---|---|
| Process definition | Establish organizational standard processes | Project start |
| Reviews and audits | Inspect work products against standards | Every phase |
| Standards enforcement | Ensure coding standards, documentation standards followed | Continuous |
| Defect tracking | Record, classify, track all defects to resolution | Continuous |
| Process measurement | Collect metrics on process performance | Continuous |
| Training | Ensure team has required skills | As needed |
| Change management | Formal process for handling changes | When changes occur |
| Risk management | Identify and mitigate quality risks | Planning and ongoing |

### Defect Classification

| Dimension | Categories |
|---|---|
| **Severity** | Critical, Major, Minor, Cosmetic |
| **Priority** | Immediate, High, Medium, Low |
| **Type** | Logic, Computation, Interface, Data handling, Performance |
| **Phase introduced** | Requirements, Design, Coding, Testing |
| **Phase detected** | Requirements review, Design review, Code review, Testing, Production |

### Defect Life Cycle

```
New → Assigned → Open → Fixed → Verified → Closed
                   │                          ↑
                   └── Deferred ──────────────┘
                   │
                   └── Rejected (Not a bug) ──→ Closed
                   │
                   └── Reopened ──→ Fixed ──→ Verified ──→ Closed
```

---

## IEEE Software Engineering Standards

### Key Standards Overview

| Standard | Title | Purpose |
|---|---|---|
| **IEEE 730** | Software Quality Assurance Processes | Defines SQA activities and plan content |
| **IEEE 828** | Configuration Management in Systems and Software Engineering | CM planning and activities |
| **IEEE 829** | Standard for Software and System Test Documentation | Test plan, test case, test report formats |
| **IEEE 830** | Recommended Practice for SRS | Requirements specification format |
| **IEEE 1012** | System, Software, and Hardware Verification and Validation | V&V processes and activities |
| **IEEE 1016** | Software Design Descriptions | Design document structure |
| **IEEE 1028** | Software Reviews and Audits | Types and processes for reviews |
| **IEEE 1058** | Software Project Management Plans | Project planning document structure |
| **IEEE 1061** | Standard for Software Quality Metrics Methodology | Framework for selecting quality metrics |
| **IEEE 12207** | Systems and Software Engineering — Life Cycle Processes | Comprehensive life cycle framework |

### IEEE 730: SQA Plan Structure

```
1. Purpose
2. Reference documents
3. Management
   3.1 Organization
   3.2 Tasks
   3.3 Responsibilities
4. Documentation
5. Standards, practices, conventions, and metrics
6. Software reviews
7. Test
8. Problem reporting and corrective action
9. Tools, techniques, and methodologies
10. Code control
11. Media control
12. Supplier control
13. Records collection, maintenance, and retention
14. Training
15. Risk management
```

### IEEE 829: Test Documentation

| Document | Purpose |
|---|---|
| Test Plan | Overall test strategy, schedule, resources, scope |
| Test Design Specification | Refinement of test approach for specific features |
| Test Case Specification | Input data, expected results, preconditions |
| Test Procedure Specification | Step-by-step instructions for executing tests |
| Test Item Transmittal Report | Items delivered for testing |
| Test Log | Chronological record of test execution |
| Test Incident Report | Document any unexpected event during testing |
| Test Summary Report | Summary of results, deviations, assessment |

### IEEE 12207: Life Cycle Processes

Organizes processes into categories:

```
┌───────────────────────────────────────────────────────┐
│                  IEEE/ISO 12207                        │
├───────────────────────────────────────────────────────┤
│ Agreement Processes: Acquisition, Supply               │
├───────────────────────────────────────────────────────┤
│ Organizational Project-Enabling Processes:             │
│   Life cycle model mgmt, Infrastructure mgmt,         │
│   Portfolio mgmt, Human resource mgmt, Quality mgmt   │
├───────────────────────────────────────────────────────┤
│ Technical Management Processes:                        │
│   Project planning, Assessment & control,              │
│   Decision management, Risk management,                │
│   Configuration management, Information management     │
├───────────────────────────────────────────────────────┤
│ Technical Processes:                                   │
│   Business/Mission analysis, Stakeholder needs,        │
│   System requirements, Architecture, Design,           │
│   Implementation, Integration, Verification,           │
│   Transition, Validation, Operation, Maintenance,      │
│   Disposal                                             │
└───────────────────────────────────────────────────────┘
```

---

## Software Process Improvement

### Six Sigma for Software

Uses DMAIC cycle: **D**efine → **M**easure → **A**nalyze → **I**mprove → **C**ontrol

Goal: Reduce defect rate to 3.4 per million opportunities (6σ level).

| Sigma Level | Defects per Million | Yield |
|---|---|---|
| 1σ | 691,462 | 30.85% |
| 2σ | 308,538 | 69.15% |
| 3σ | 66,807 | 93.32% |
| 4σ | 6,210 | 99.38% |
| 5σ | 233 | 99.977% |
| 6σ | 3.4 | 99.99966% |

### PSP/TSP (Personal/Team Software Process)

**PSP:** Individual developers measure their own performance (time tracking, defect logging, size estimation, quality planning).

**TSP:** Teams apply PSP data to manage projects. Establishes team goals, defines roles, creates plans based on historical data.

### ISO 9001 for Software

A quality management standard requiring:
- Documented quality management system
- Management commitment
- Resource management
- Product realization processes
- Measurement, analysis, and improvement

Not software-specific but widely applied to software organizations.

---

## Verification and Validation (V&V)

| Aspect | Verification | Validation |
|---|---|---|
| Question | "Are we building the product right?" | "Are we building the right product?" |
| Focus | Process conformance | Product correctness |
| Activities | Reviews, inspections, walkthroughs | Testing, prototyping, user acceptance |
| Timing | Every phase | Post-implementation (also requirements validation early) |

### Static vs. Dynamic V&V

**Static analysis** examines code without executing it: code reviews, inspections, formal methods, static analyzers (lint tools), symbolic execution.

**Dynamic analysis** executes the code: unit testing, integration testing, system testing, performance testing.

Both are necessary — static methods find defects earlier and more cheaply; dynamic methods verify runtime behavior.
