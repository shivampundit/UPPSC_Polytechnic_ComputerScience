# Chapter 5: Quality Management and Software Metrics

## Software Quality in Project Context

Quality management ensures that project processes and deliverables meet defined standards. It includes quality planning, quality assurance (process-oriented), and quality control (product-oriented).

### Quality Planning

| Activity | Description |
|---|---|
| Define quality standards | Which standards apply (ISO 9001, IEEE, organizational) |
| Define quality metrics | Defect density, test coverage, cyclomatic complexity |
| Define QA activities | Reviews, audits, process checks at each phase |
| Define QC activities | Testing types, inspections, acceptance criteria |
| Assign responsibilities | Who performs QA/QC, who reviews results |

---

## Software Metrics

### Categories of Metrics

| Category | Purpose | Examples |
|---|---|---|
| **Process metrics** | Evaluate development process effectiveness | Defect removal efficiency, review effectiveness |
| **Product metrics** | Evaluate software product quality | Defect density, cyclomatic complexity, LOC |
| **Project metrics** | Track project progress | Schedule variance, cost variance, effort spent |

### Size Metrics

| Metric | Description | When Used |
|---|---|---|
| LOC (Lines of Code) | Physical or logical lines | After coding |
| KLOC | Thousands of LOC | Effort/defect normalization |
| Function Points (FP) | User-visible functionality units | After requirements |
| Object Points | Screens, reports, 3GL modules (COCOMO II) | Early prototyping |
| Use Case Points | Complexity-weighted use case count | After use case analysis |

### Complexity Metrics

| Metric | Formula / Description |
|---|---|
| **Cyclomatic Complexity** (McCabe) | $V(G) = E - N + 2P$ — number of independent paths |
| **Halstead Volume** | $V = N \times \log_2(n)$ where $N$ = total operators + operands, $n$ = distinct |
| **Halstead Difficulty** | $D = \frac{n_1}{2} \times \frac{N_2}{n_2}$ |
| **Halstead Effort** | $E = D \times V$ |
| **Maintainability Index** | $MI = 171 - 5.2\ln(V) - 0.23V(G) - 16.2\ln(LOC)$ (range 0–171) |

### Cyclomatic Complexity Interpretation

| V(G) Range | Risk Evaluation | Testability |
|---|---|---|
| 1–10 | Simple, low risk | Easy to test |
| 11–20 | Moderate complexity | Requires careful testing |
| 21–50 | Complex, high risk | Difficult to test |
| > 50 | Untestable, very high risk | Should be refactored |

### Object-Oriented Metrics (Chidamber-Kemerer Suite)

| Metric | Abbreviation | Description | Target |
|---|---|---|---|
| Weighted Methods per Class | WMC | Sum of complexity of methods | Low (< 20) |
| Depth of Inheritance Tree | DIT | Max levels from root class | Low (< 5) |
| Number of Children | NOC | Immediate subclasses | Moderate |
| Coupling Between Objects | CBO | Number of other classes a class depends on | Low (< 7) |
| Response For a Class | RFC | Methods that can be invoked in response to a message | Low |
| Lack of Cohesion in Methods | LCOM | Methods not sharing instance variables | Low |

---

## Defect Metrics

| Metric | Formula | Interpretation |
|---|---|---|
| **Defect Density** | Defects / KLOC | Quality indicator per unit of code |
| **Defect Removal Efficiency** | $\frac{D_{removed}}{D_{total}} \times 100\%$ | Process effectiveness |
| **Defect Injection Rate** | Defects introduced per phase | Where are defects born? |
| **Defect Detection Rate** | Defects found per phase | Where are defects caught? |

### Defect Phase Distribution (typical)

| Phase Introduced | % of Defects | Cost to Fix (relative) |
|---|---|---|
| Requirements | 20% | 1× |
| Design | 30% | 5× |
| Coding | 35% | 10× |
| Testing | 10% | 20× |
| Production | 5% | 100× |

```
Cost to fix a defect grows exponentially across phases:

Requirements:  █ (1×)
Design:        █████ (5×)
Coding:        ██████████ (10×)
Testing:       ████████████████████ (20×)
Production:    ████████████████████████████████████████████████████████ (100×)
```

---

## Software Reviews

### Types of Reviews

| Review Type | Formality | Led By | Purpose |
|---|---|---|---|
| **Management Review** | High | Senior management | Project status, decisions |
| **Technical Review** | Medium-High | Qualified moderator | Evaluate technical work products |
| **Walkthrough** | Medium | Author | Educate, find defects |
| **Inspection** (Fagan) | High | Trained moderator | Systematic defect detection |
| **Peer Review** | Low-Medium | Peer | Quick quality check |

### Inspection Effectiveness

Inspections are the most effective defect detection method:

| Method | Defect Detection Rate |
|---|---|
| Fagan Inspection | 60–90% |
| Walkthrough | 30–50% |
| Unit Testing | 15–50% |
| Integration Testing | 25–40% |
| System Testing | 25–55% |
| Beta Testing | 20–40% |

### Cost of Quality

| Category | Description | Examples |
|---|---|---|
| **Prevention costs** | Prevent defects from being introduced | Training, process improvement, tools |
| **Appraisal costs** | Detect defects before delivery | Testing, reviews, inspections |
| **Internal failure costs** | Fix defects found before delivery | Rework, retesting |
| **External failure costs** | Fix defects found after delivery | Support calls, patches, liability |

```
                                Total Quality Cost
                                       │
         ┌─────────────────────────────┼─────────────────────────┐
         │                             │                         │
    Prevention +                  Internal +                  Total
    Appraisal                    External Failure              Cost
         │                             │                         │
         │    \                   /    │                    \    │   /
         │     \                 /     │                     \   │  /
         │      \               /      │                      \  │ /
         │       \ ___optimal__/       │                       \ │/
         │                             │                        \/
    ─────┴─────────────────────────────┴────────────────────────┴──►
     Low quality              Moderate                    High quality
                    Optimal quality level minimizes total cost
```

---

## Goal-Question-Metric (GQM) Approach

Developed by Basili and Rombach. A structured approach to defining metrics:

1. **Goal:** Define a measurement goal (e.g., "Improve defect detection")
2. **Questions:** Formulate questions to characterize the goal (e.g., "What is the current defect detection rate per phase?")
3. **Metrics:** Define metrics to answer each question (e.g., "Defects found in review / total defects")

### GQM Example

```
Goal: Improve code quality in the project
├── Q1: How complex is the code?
│   ├── M1: Average cyclomatic complexity per module
│   └── M2: Halstead maintenance effort
├── Q2: How many defects exist?
│   ├── M3: Defect density (defects/KLOC)
│   └── M4: Defect severity distribution
└── Q3: How effective are reviews?
    ├── M5: Defect detection rate per review
    └── M6: Review coverage (% of modules reviewed)
```

---

## Reliability Metrics

| Metric | Formula |
|---|---|
| **Mean Time To Failure (MTTF)** | Average time between failures |
| **Mean Time To Repair (MTTR)** | Average time to fix after failure |
| **Mean Time Between Failures (MTBF)** | $MTBF = MTTF + MTTR$ |
| **Availability** | $A = \frac{MTTF}{MTTF + MTTR} \times 100\%$ |

### Availability Levels

| Availability | Downtime/Year | Classification |
|---|---|---|
| 99% (2 nines) | 3.65 days | Standard |
| 99.9% (3 nines) | 8.76 hours | High |
| 99.99% (4 nines) | 52.56 minutes | Very high |
| 99.999% (5 nines) | 5.26 minutes | Ultra-high (telecom) |
