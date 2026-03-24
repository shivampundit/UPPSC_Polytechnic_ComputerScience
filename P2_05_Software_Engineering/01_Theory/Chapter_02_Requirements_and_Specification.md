# Chapter 2: Software Requirements and Specification

## Requirements Engineering

Requirements engineering is the systematic process of discovering, analyzing, documenting, and validating the services and constraints under which a software system must operate.

### Types of Requirements

| Type | Description | Example |
|---|---|---|
| **Functional** | What the system should do — specific behaviors, functions | "The system shall generate a monthly sales report" |
| **Non-functional** | Quality attributes and constraints | "Response time < 2 seconds for 95% of queries" |
| **Domain** | Requirements derived from the application domain | "Tax calculations must follow current tax code" |

### Non-Functional Requirements Classification

```
Non-Functional Requirements
├── Product Requirements
│   ├── Performance (speed, throughput, latency)
│   ├── Reliability (MTBF, availability %)
│   ├── Usability (training time, error rate)
│   ├── Portability (platform independence)
│   └── Space (memory, disk)
├── Organizational Requirements
│   ├── Delivery (schedule constraints)
│   ├── Standards (coding standards, process standards)
│   └── Implementation (language, platform, tools)
└── External Requirements
    ├── Regulatory (legal compliance)
    ├── Ethical (privacy, data protection)
    └── Interoperability (interface with other systems)
```

Non-functional requirements are often **more critical** than functional ones — a system that is functionally correct but too slow or unreliable is useless.

### Measurable Non-Functional Requirements

| Property | Metric | Example Target |
|---|---|---|
| Speed | Transactions/second, response time | < 1s response for 99% of requests |
| Reliability | Mean time to failure (MTTF) | MTTF > 1000 hours |
| Availability | Uptime percentage | 99.99% (≈ 52 min downtime/year) |
| Robustness | Recovery time after failure | < 5 min to full recovery |
| Portability | Number of target platforms | Runs on Windows, Linux, macOS |
| Usability | Training time | < 2 hours for basic operations |

---

## Requirements Elicitation Techniques

### Comparison of Techniques

| Technique | Strengths | Weaknesses | Best For |
|---|---|---|---|
| **Interviews** | Rich, detailed information; follow-up possible | Time-consuming; interviewer bias | Understanding individual stakeholder views |
| **Questionnaires** | Large number of respondents; quantitative data | Low response rate; limited depth | Gathering broad opinions |
| **Observation** | Reveals actual (vs. stated) workflows | Hawthorne effect; time-intensive | Understanding current processes |
| **Document analysis** | Access to existing domain knowledge | May be outdated; interpretation needed | Regulated/legacy systems |
| **Prototyping** | Clarifies vague requirements visually | Can raise unrealistic expectations | UI-heavy systems |
| **Brainstorming** | Generates creative solutions | Groupthink risk; dominant personalities | Early ideation |
| **Use cases/Scenarios** | Captures user-system interactions clearly | Can miss non-functional requirements | Interactive systems |
| **Ethnography** | Deep understanding of work context | Very time-consuming | Cooperative work systems |
| **JAD workshops** | Resolves conflicts; builds consensus | Costly to organize; scheduling | Large stakeholder groups |

### Use Case Modeling

A use case describes a sequence of interactions between an actor and the system to achieve a goal.

```
┌──────────────────────────────────────┐
│           Library System             │
│                                      │
│   ┌─────────────┐                    │
│   │ Borrow Book │◄─── Borrower      │
│   └──────┬──────┘     (Actor)        │
│          │                           │
│   ┌──────▼──────┐                    │
│   │ Check Avail │                    │
│   └──────┬──────┘                    │
│          │ «extends»                 │
│   ┌──────▼──────┐                    │
│   │ Reserve Book│                    │
│   └─────────────┘                    │
│                                      │
│   ┌─────────────┐                    │
│   │ Return Book │◄─── Borrower       │
│   └──────┬──────┘                    │
│          │ «includes»                │
│   ┌──────▼──────┐                    │
│   │Calculate Fine│◄─── Librarian     │
│   └─────────────┘     (Actor)        │
└──────────────────────────────────────┘
```

**Relationships:**
- **Include:** A use case always includes another (mandatory sub-behavior)
- **Extend:** A use case optionally extends another (conditional behavior)
- **Generalization:** One use case inherits from another

---

## Requirements Analysis

### Data Flow Diagrams (DFDs)

DFDs model the flow of data through a system at different levels of abstraction.

**Notation:**
| Symbol | Meaning |
|---|---|
| Circle/Bubble | Process (transforms data) |
| Arrow | Data flow |
| Open rectangle | Data store |
| Rectangle | External entity |

**Levels:**
- **Context diagram (Level 0):** Single process representing entire system
- **Level 1:** Major sub-processes
- **Level 2+:** Further decomposition

```
                  Context Diagram (Level 0)
    ┌─────────┐                            ┌─────────┐
    │ Customer │──── Order ────→ ┌────┐ ──→│ Supplier│
    │          │◄── Invoice ──── │ OMS│ ◄──│         │
    └─────────┘                  └────┘    └─────────┘
                               Order Mgmt
                                System
```

### Entity-Relationship Diagrams

Used to model data requirements. Key concepts: entities, attributes, relationships (1:1, 1:N, M:N), cardinality constraints.

### Data Dictionary

A structured repository defining all data elements:

| Entry | Definition |
|---|---|
| order_id | Unique identifier, 10-digit integer, auto-generated |
| order_date | Date of order placement, format YYYY-MM-DD |
| customer_name | String, max 100 chars, required |
| order_total | Decimal(10,2), computed sum of line items |

---

## Software Requirements Specification (SRS)

The SRS is the **definitive document** describing what the software must do. It serves as a contract between developers and stakeholders.

### IEEE 830 Standard Structure

```
1. Introduction
   1.1 Purpose
   1.2 Scope
   1.3 Definitions, Acronyms, Abbreviations
   1.4 References
   1.5 Overview
2. Overall Description
   2.1 Product Perspective
   2.2 Product Functions
   2.3 User Characteristics
   2.4 Constraints
   2.5 Assumptions and Dependencies
3. Specific Requirements
   3.1 External Interface Requirements
   3.2 Functional Requirements
   3.3 Performance Requirements
   3.4 Design Constraints
   3.5 Software System Attributes
   3.6 Other Requirements
```

### Properties of a Good SRS

| Property | Description |
|---|---|
| **Correct** | Every requirement reflects an actual need |
| **Unambiguous** | Each requirement has exactly one interpretation |
| **Complete** | All requirements and responses to all inputs documented |
| **Consistent** | No contradictions between requirements |
| **Ranked** | Requirements prioritized (essential, desirable, optional) |
| **Verifiable** | Each requirement can be tested or measured |
| **Modifiable** | Structure allows easy changes without ripple effects |
| **Traceable** | Each requirement traceable to origin and to design/test |

### Requirements Validation Techniques

| Technique | Description |
|---|---|
| Reviews/Inspections | Systematic manual examination by a team |
| Prototyping | Build executable model to validate understanding |
| Test-case generation | Write test cases from requirements — reveals ambiguity |
| Consistency analysis | Check for contradictions using formal methods or tools |
| Model validation | Verify data models, state models against requirements |

---

## Requirements Traceability

A **traceability matrix** maps each requirement to its source (backward traceability) and to design, code, and test artifacts (forward traceability).

```
Requirement → Design Element → Code Module → Test Case
   R1      →    D1.1, D1.2  →   M1, M2    →  TC1, TC2
   R2      →    D2.1        →   M3         →  TC3, TC4
   R3      →    D1.1, D3.1  →   M1, M4    →  TC5
```

This ensures no requirement is overlooked during implementation and no implemented feature lacks a rationale.

---

## Requirements Management

Requirements inevitably change. Requirements management involves:

- **Change control process:** Formal request → impact analysis → approval/rejection → implementation
- **Version control:** Each SRS revision tracked
- **Impact analysis:** Assess effect of proposed change on schedule, cost, other requirements
- **Baseline management:** Approved set of requirements at a point in time

### Common Causes of Requirements Change

| Cause | Example |
|---|---|
| Business environment changes | New regulations, market shifts |
| Stakeholder understanding improves | Users realize they need different features |
| Technology changes | New platform capabilities |
| Scope creep | Uncontrolled addition of features |
| Priority shifts | Business strategy changes |
