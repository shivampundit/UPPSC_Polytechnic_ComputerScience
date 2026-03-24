# Chapter 7: Software Maintenance, Reuse, and Support Processes

## Software Maintenance

Software maintenance is the modification of a software product after delivery to correct faults, improve performance, or adapt to a changed environment. It typically consumes **60–80%** of total software life-cycle costs.

### Types of Maintenance (IEEE 14764 / Lientz & Swanson)

| Type | Purpose | Typical % of Effort | Example |
|---|---|---|---|
| **Corrective** | Fix discovered defects | ~20% | Fix calculation error in tax module |
| **Adaptive** | Adapt to changed environment | ~25% | Port application to new OS version |
| **Perfective** | Improve performance or add features per user request | ~50% | Optimize database queries, add export feature |
| **Preventive** | Improve maintainability, prevent future problems | ~5% | Refactor legacy code, update documentation |

```
                  Maintenance Effort Distribution
    ┌────────────────────────────────────────────────┐
    │████████████████████████████████████████ 50%     │ Perfective
    │██████████████████████████ 25%                   │ Adaptive
    │████████████████████ 20%                         │ Corrective
    │████ 5%                                          │ Preventive
    └────────────────────────────────────────────────┘
```

### Maintenance Process (IEEE 14764)

```
Problem/Modification  →  Analysis &  →  Design &  →  Implementation  →  Review &  →  Acceptance
    Request              Planning       Modification    & Testing       Migration     & Delivery
```

### Lehman's Laws of Software Evolution

| Law | Statement | Implication |
|---|---|---|
| **Continuing Change** | A system must be continually adapted or it becomes less satisfactory | Maintenance is inevitable |
| **Increasing Complexity** | Structure degrades with changes unless effort is made to reduce complexity | Entropy grows without refactoring |
| **Self-Regulation** | Evolution process is self-regulating with statistically determinable trends | Change rate tends to be stable |
| **Conservation of Organizational Stability** | Average effective global activity rate is invariant over product lifetime | Adding people doesn't speed up evolution |
| **Conservation of Familiarity** | Incremental growth rate tends to be constant over releases | Too much change per release causes problems |
| **Continuing Growth** | Functional content must increase to maintain user satisfaction | Users always want more features |
| **Declining Quality** | Quality declines unless rigorously maintained and adapted | Without active quality effort, perception worsens |
| **Feedback System** | Evolution processes are multi-level feedback systems | Must monitor and respond to feedback at all levels |

### Software Aging (Parnas)

Software ages due to:
1. **Failure to adapt** to changing environments
2. **Design degradation** from poorly planned changes

**Counter-measures:** Preventive maintenance, documentation, systematic refactoring, design for change.

---

## Software Reuse

Software reuse is the process of creating systems from existing software components rather than building from scratch.

### Levels of Reuse

| Level | What Is Reused | Example |
|---|---|---|
| **Code** | Functions, classes, modules | Math libraries, string utilities |
| **Design** | Design patterns, architectural patterns | MVC pattern applied to new app |
| **Component** | Complete, self-contained units | Authentication service, logging framework |
| **Architecture** | Architectural frameworks | Microservices template, web app framework |
| **Domain** | Entire domain-specific solutions | ERP modules, CMS platforms |
| **Specification** | Requirement patterns | E-commerce checkout flow specifications |

### Reuse Approaches

| Approach | Description | Example |
|---|---|---|
| **Libraries** | Collections of reusable functions | Standard library, Apache Commons |
| **Frameworks** | Inversion of control — framework calls your code | Spring, Django, React |
| **Component-based SE** | Construct systems by integrating pre-built components | COTS integration, microservices |
| **Design patterns** | Reusable solutions to common design problems | Observer, Factory, Strategy |
| **Application generators** | Generate complete applications from specifications | Report generators, CASE tools |
| **Product lines** | Family of products sharing a common platform | Android variants, Office suite |
| **Service-oriented** | Reuse via web services and APIs | REST APIs, cloud services |

### Component-Based Software Engineering (CBSE)

```
Requirements → Search/Select → Adapt components → Integrate → Test
                components      (wrapper, glue code)
```

**Key challenges:**
- **Component certification:** How to trust third-party components?
- **Interface mismatch:** Adapters/wrappers needed
- **Composition predictability:** Will combined components meet quality requirements?
- **Finding components:** Need repositories with good classification and search

### Benefits vs. Costs of Reuse

| Benefits | Costs |
|---|---|
| Reduced development time | Cost of making reusable (3× initial cost, Boehm) |
| Lower defect rate (proven components) | Search and evaluation cost |
| Standards compliance | Integration and adaptation cost |
| Lower maintenance cost | Dependency on external suppliers |
| Faster time to market | Loss of full control over component |

---

## Software Support Processes

### Software Configuration Management (SCM)

SCM identifies, organizes, and controls changes to software throughout the life cycle.

**Four SCM Activities:**

| Activity | Description |
|---|---|
| **Configuration Identification** | Identify and name all configuration items (CIs) |
| **Configuration Control** | Manage changes through formal change control process |
| **Configuration Status Accounting** | Record and report status of CIs and change requests |
| **Configuration Audit** | Verify CIs are complete, consistent, and traceable |

### Change Control Process

```
Change Request → Impact Analysis → Change Control Board (CCB) Decision
                                          │
                              ┌───────────┼───────────┐
                              │           │           │
                           Approved    Deferred    Rejected
                              │
                    Implement Change → Test → Update Baseline → Close
```

**Change Control Board (CCB):** Cross-functional group that evaluates and approves/rejects change requests. Members typically include project manager, technical lead, QA, and customer representative.

### Baseline Management

A **baseline** is an approved configuration at a specific point in time. Changes to baselines require formal change control.

| Baseline | When Set | Contents |
|---|---|---|
| Functional baseline | After requirements review | Approved SRS |
| Allocated baseline | After design review | Approved SDD |
| Product baseline | After acceptance testing | All deliverable items |

---

## Risk Management

### Risk Categories

| Category | Examples |
|---|---|
| **Technical** | Unproven technology, complexity, performance uncertainty |
| **Project** | Schedule, budget, resource, scope risks |
| **Business** | Market changes, organizational changes, funding |
| **External** | Regulatory changes, vendor dependencies, force majeure |

### Risk Management Process

```
Identification → Analysis → Prioritization → Planning → Monitoring → Control
                   │              │
              Probability ×    Risk Exposure
              Impact = RE     (prioritize by RE)
```

$$Risk\ Exposure = Probability \times Impact$$

| Risk | Probability | Impact ($) | Exposure ($) | Mitigation |
|---|---|---|---|---|
| Key developer leaves | 0.3 | 50,000 | 15,000 | Cross-training, documentation |
| Technology doesn't perform | 0.2 | 100,000 | 20,000 | Proof of concept early |
| Requirements change late | 0.5 | 30,000 | 15,000 | Agile approach, change buffer |
| Integration failure | 0.4 | 40,000 | 16,000 | Continuous integration |

### RMMM Plan

**Risk Mitigation, Monitoring, and Management Plan** defines:
- **Mitigation strategy:** Steps to reduce probability or impact
- **Monitoring indicators:** Metrics and triggers that indicate risk is materializing
- **Contingency plan:** Actions if risk occurs despite mitigation

---

## Software Retirement (End of Life)

```
Usage declining → Plan retirement → Notify users → Data migration → Archive → Decommission
```

**Retirement reasons:** Technology obsolescence, high maintenance cost, replacement available, business need disappeared.

**Key activities:** Archive all source code, documentation, and data. Migrate users to replacement system. Maintain read-only access to archived data as required by regulations.
