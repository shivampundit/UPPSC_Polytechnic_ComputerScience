# Chapter 1: Introduction and Software Life-Cycle Models

## What Is Software Engineering?

Software engineering is the systematic application of engineering principles to the development, operation, and maintenance of software. Unlike ad-hoc programming, it emphasizes disciplined processes, quality assurance, and predictable outcomes.

### Software vs. Hardware Characteristics

| Characteristic | Software | Hardware |
|---|---|---|
| Wear-out | Does not wear out — deteriorates through change | Physical degradation over time |
| Manufacturing | Developed/engineered, not manufactured | Mass-produced after design |
| Failure curve | "Bathtub" only at start; spikes at change points | Classic bathtub curve |
| Components | Mostly custom-built | Can use standard off-the-shelf parts |
| Visibility | Intangible, logical | Tangible, physical |
| Change cost | Seemingly easy but increasingly expensive | Clearly expensive |

### Software Crisis

The term "software crisis" (coined at the 1968 NATO conference) describes recurring problems:

- Projects delivered **late** and **over budget**
- Software that doesn't meet user requirements
- Code that is **unmaintainable** and poorly documented
- Defects discovered late in the life cycle

These problems motivated the formalization of software engineering as a discipline.

### Software Characteristics

Software is characterized by **complexity**, **conformity** (must conform to external interfaces), **changeability** (pressure to change is constant), and **invisibility** (no geometric representation). These are Brooks's "essential difficulties" from *No Silver Bullet* (1987).

---

## Software Process

A **software process** is a structured set of activities required to develop a software system. Every process includes:

```
Specification → Design → Implementation → Validation → Evolution
```

### Process Framework Activities

```
┌──────────────────────────────────────────────────┐
│              SOFTWARE PROCESS                     │
├──────────────────────────────────────────────────┤
│  Communication → Planning → Modeling →            │
│  Construction → Deployment                        │
├──────────────────────────────────────────────────┤
│  Umbrella Activities (applied throughout):        │
│  - Project tracking     - Risk management         │
│  - Quality assurance    - Configuration mgmt      │
│  - Technical reviews    - Reusability mgmt        │
└──────────────────────────────────────────────────┘
```

---

## Software Life-Cycle Models

### 1. Waterfall Model (Royce, 1970)

A sequential, phase-driven model where each phase must complete before the next begins.

```
Requirements ──→ Design ──→ Implementation ──→ Testing ──→ Deployment ──→ Maintenance
      │             │            │                │            │
      └─────────────┴────────────┴────────────────┴────────────┘
                    (feedback loops — limited in practice)
```

| Strength | Weakness |
|---|---|
| Simple, easy to manage | Inflexible to changing requirements |
| Well-defined milestones | Working software produced late |
| Suitable for well-understood projects | High risk if requirements are uncertain |
| Extensive documentation | "Blocking states" — teams idle waiting |

**Best for:** Projects with stable, well-documented requirements (e.g., government contracts with fixed specs).

### 2. V-Model (Verification and Validation)

An extension of the waterfall model that pairs each development phase with a corresponding testing phase.

```
Requirements Analysis  ←─────────────→  Acceptance Testing
        │                                       ↑
  System Design        ←─────────────→  System Testing
        │                                       ↑
 Architecture Design   ←─────────────→  Integration Testing
        │                                       ↑
   Module Design       ←─────────────→  Unit Testing
        │                                       ↑
        └──────────── Coding ──────────────────┘
```

Each left-side phase produces test plans for its corresponding right-side testing phase. This ensures **traceability** between requirements and tests.

### 3. Incremental Model

Delivers the system in increments, each adding functionality. Combines elements of waterfall applied iteratively.

```
Increment 1: [Req → Design → Code → Test] → Core functionality
Increment 2: [Req → Design → Code → Test] → + Feature set A
Increment 3: [Req → Design → Code → Test] → + Feature set B
         ...
```

| Aspect | Detail |
|---|---|
| Risk reduction | Core features delivered and tested early |
| User feedback | Available after each increment |
| Staffing | Can use incremental staffing approach |
| Prioritization | High-priority features delivered first |

### 4. RAD Model (Rapid Application Development)

A high-speed adaptation of the waterfall model using component-based construction and time-boxing (60–90 day cycles).

**Phases:** Business modeling → Data modeling → Process modeling → Application generation → Testing & turnover

**Constraints:** Requires sufficient human resources for parallel teams. Not suitable for systems that cannot be properly modularized or when technical risks are high.

### 5. Evolutionary Models

#### 5a. Prototyping

```
Listen to customer → Build/revise prototype → Customer evaluates
        ↑                                           │
        └───────────────────────────────────────────┘
```

**Throwaway prototype:** Built quickly to clarify requirements, then discarded.
**Evolutionary prototype:** Refined iteratively into the final system.

**Risk:** Customer may mistake the prototype for a finished product; developers may make poor implementation choices under time pressure that persist in the final system.

#### 5b. Spiral Model (Boehm, 1988)

Combines iterative development with systematic risk analysis. Each loop through the spiral passes through four quadrants:

```
                    Planning
                       │
            ┌──────────┼──────────┐
            │          │          │
   Risk ────┤    [Start here]    ├──── Customer
  Analysis  │          │          │   Evaluation
            │          │          │
            └──────────┼──────────┘
                       │
                  Engineering
```

**Quadrants per iteration:**
1. **Determine objectives**, alternatives, constraints
2. **Evaluate alternatives**, identify and resolve risks
3. **Develop and verify** the next-level product
4. **Plan** the next iteration

| Spiral Model Strength | Detail |
|---|---|
| Risk-driven | Explicit risk analysis at each iteration |
| Flexible | Can incorporate other models (waterfall, prototyping) |
| Realistic | Allows requirement changes as understanding grows |
| Early feedback | Customer evaluates at each iteration |

**Weakness:** Complex to manage; relies heavily on risk assessment expertise.

### 6. Concurrent Development Model

All activities (modeling, communication, construction) exist simultaneously in different states (under development, awaiting changes, under review, done). Activities transition between states based on triggering events.

### 7. Agile Models

Agile methods emphasize individuals and interactions, working software, customer collaboration, and responding to change (Agile Manifesto, 2001).

#### Extreme Programming (XP)

| Practice | Description |
|---|---|
| Planning game | User stories estimated and prioritized |
| Small releases | Frequent releases in short cycles |
| Pair programming | Two programmers at one workstation |
| Test-driven development | Write tests before code |
| Continuous integration | Integrate and test several times daily |
| Refactoring | Improve code structure without changing behavior |
| Simple design | Simplest solution that works |
| Collective ownership | Anyone can change any code |
| 40-hour week | Sustainable pace |
| On-site customer | Customer always available |

#### Scrum

```
Product Backlog → Sprint Planning → Sprint (2-4 weeks) → Sprint Review → Sprint Retrospective
                                        │
                                  Daily Standup
                                  (15 min max)
```

**Roles:** Product Owner, Scrum Master, Development Team
**Artifacts:** Product Backlog, Sprint Backlog, Increment
**Events:** Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective

#### Kanban

Uses a visual board with WIP (Work In Progress) limits per column. Flow-based rather than iteration-based. Columns typically: Backlog → In Progress → Review → Done.

---

## Model Selection Criteria

| Factor | Recommended Model |
|---|---|
| Requirements well understood and stable | Waterfall or V-Model |
| Requirements unclear, need exploration | Prototyping or Spiral |
| Early delivery of partial functionality needed | Incremental |
| High risk, large system | Spiral |
| Small team, changing requirements | Agile (XP/Scrum) |
| Time-constrained with modular system | RAD |
| Safety-critical system | V-Model |

---

## CMMI (Capability Maturity Model Integration)

A process improvement framework with five maturity levels:

| Level | Name | Characteristics |
|---|---|---|
| 1 | Initial | Ad hoc, chaotic, success depends on individuals |
| 2 | Managed | Project-level processes planned and tracked |
| 3 | Defined | Organization-wide standard processes |
| 4 | Quantitatively Managed | Processes measured and controlled statistically |
| 5 | Optimizing | Continuous process improvement using quantitative feedback |

---

## Key Formulas and Metrics

**Lines of Code (LOC):** Simple size measure — problematic across languages.
**Function Points (FP):** Language-independent size measure based on inputs, outputs, inquiries, files, interfaces.

$$FP = UFC \times CAF$$

Where UFC = Unadjusted Function Count, CAF = Complexity Adjustment Factor (0.65 to 1.35).
