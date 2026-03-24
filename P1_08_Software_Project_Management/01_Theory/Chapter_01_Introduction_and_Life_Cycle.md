# Chapter 1: Fundamentals of Software Project Management

## What Is Software Project Management?

Software Project Management (SPM) is the discipline of planning, organizing, monitoring, and controlling all aspects of a software project to achieve defined objectives within constraints of time, cost, quality, and scope.

### Why Software Projects Fail

| Failure Factor | Frequency | Root Cause |
|---|---|---|
| Incomplete requirements | Very common | Poor elicitation, scope creep |
| Lack of user involvement | Common | Stakeholders not engaged |
| Unrealistic expectations | Common | Poor estimation, over-promising |
| Changing requirements | Common | No change control process |
| Poor planning | Common | Insufficient upfront analysis |
| Technology incompetence | Moderate | Wrong technology choice |
| Lack of resources | Moderate | Budget or staffing constraints |
| Lack of management support | Moderate | Organizational issues |

The Standish Group CHAOS reports consistently show only ~30% of projects fully succeed.

### The Triple Constraint (Iron Triangle)

```
            Scope
           /     \
          /       \
         /   Quality\
        /   (center) \
       /               \
      /                 \
    Time ──────────── Cost
```

Any change to one constraint affects the others. Quality is the result of balancing all three. A fourth dimension — **risk** — also influences all decisions.

---

## Project Life Cycle vs. Product Life Cycle

| Aspect | Project Life Cycle | Product Life Cycle |
|---|---|---|
| Scope | From project initiation to closure | From product conception to retirement |
| Duration | Bounded (has start and end) | Longer — includes maintenance and evolution |
| Activities | Planning, execution, monitoring, closure | Concept, development, deployment, operations, retirement |
| Phases | Initiation → Planning → Execution → Closure | Concept → Development → Deployment → Operations → Retirement |

```
Product Life Cycle:
┌─────────┬──────────────────┬────────────────┬──────────────┬───────────┐
│ Concept │   Development    │   Deployment   │  Operations  │Retirement │
│         │ ┌──────────────┐ │                │  & Support   │           │
│         │ │  Project LC  │ │                │              │           │
│         │ │ (bounded)    │ │                │              │           │
│         │ └──────────────┘ │                │              │           │
└─────────┴──────────────────┴────────────────┴──────────────┴───────────┘
```

---

## Software Project Planning

### Planning Activities

| Activity | Description | Output |
|---|---|---|
| Scope definition | Define boundaries — what's included and excluded | Scope statement, WBS |
| Estimation | Estimate effort, cost, schedule | Estimates document |
| Scheduling | Create timeline with milestones | Project schedule (Gantt, network) |
| Risk planning | Identify and plan for risks | Risk register, mitigation plans |
| Resource planning | Identify skills, tools, infrastructure needed | Resource plan |
| Quality planning | Define quality standards and QA activities | Quality plan |
| Communication planning | Define reporting, meetings, escalation | Communication plan |

### Work Breakdown Structure (WBS)

A hierarchical decomposition of the total work into manageable work packages.

```
                    E-Commerce Website
                    /        |        \
              Frontend    Backend    Deployment
              /    \       /   \        |    \
          UI    Auth   API   DB    Server  CI/CD
         /  \    |     |     |
       Home Cart Login CRUD  Schema
       Page Page Page  Endpoints Design
```

**Rules:** Every item at the lowest level (work package) should be estimable (8–80 hours), assignable to one person/team, and verifiable.

---

## Project Organization

### Organizational Structures

| Structure | Description | Best For |
|---|---|---|
| **Functional** | Staff grouped by specialty (testing, development, etc.) under functional managers | Small projects within departments |
| **Projectized** | Staff assigned to projects; project manager has full authority | Large, dedicated projects |
| **Matrix (weak)** | Functional manager has more authority than project manager | Multiple small projects |
| **Matrix (balanced)** | Shared authority between functional and project managers | Medium-complexity projects |
| **Matrix (strong)** | Project manager has more authority | Complex cross-functional projects |

```
Functional:              Projectized:            Matrix:
┌──────┐                ┌──────┐               ┌──────┐
│ CEO  │                │ CEO  │               │ CEO  │
├──┬──┬┤                ├──┬──┬┤               ├──┬──┬┤
│Dev│QA│PM│             │PM1│PM2│PM3│          │Dev│QA│PM│
│  ││  ││  │            │Team│Team│Team│       │  ││  ││  │
│  ││  ││  │            │ 1  │ 2  │ 3  │      │staff assigned│
└──┴──┴──┘              └──┴──┴──┘             │across projects│
```

### Team Structures

| Structure | Description | Communication |
|---|---|---|
| **Chief Programmer Team** | One lead programmer supported by specialists (backup, librarian, admin) | Centralized through chief |
| **Egoless/Democratic** | All members equal, collective ownership | Open, peer-to-peer |
| **Hierarchical** | Traditional management hierarchy | Up/down the chain |
| **Agile/Self-organizing** | Cross-functional team, no assigned roles | Collaborative, face-to-face |

### Brooks's Law

> "Adding manpower to a late software project makes it later."

**Reason:** New members need ramp-up time, and communication overhead grows as $n(n-1)/2$ where $n$ is team size.

| Team Size | Communication Channels |
|---|---|
| 3 | 3 |
| 5 | 10 |
| 7 | 21 |
| 10 | 45 |
| 15 | 105 |
| 20 | 190 |

---

## SPM Tools

### CASE Tools (Computer-Aided Software Engineering)

| Category | Examples | Purpose |
|---|---|---|
| Upper CASE | Requirements tools, modeling tools | Analysis and design |
| Lower CASE | Code generators, testing tools | Implementation and testing |
| Integrated CASE (I-CASE) | Full life-cycle tool suites | End-to-end support |

### Planning and Scheduling Tools

| Tool | Description |
|---|---|
| **MS Project** | Industry-standard project management (Gantt, resource leveling, EVM) |
| **Jira** | Agile project tracking (backlogs, sprints, boards) |
| **Trello** | Kanban-style task management |
| **Primavera** | Enterprise project portfolio management |
| **Azure DevOps** | Integrated planning, repos, CI/CD, boards |

### MS Project Core Features

| Feature | Description |
|---|---|
| Task entry | Define tasks, durations, dependencies |
| Gantt chart view | Visual timeline with task bars |
| Resource assignment | Assign people, equipment to tasks |
| Resource leveling | Resolve over-allocation conflicts |
| Critical path | Automatically identifies critical path |
| Baseline | Save original plan for comparison |
| Tracking | Enter actual dates, effort, cost |
| EVM reporting | BCWS, BCWP, ACWP, CV, SV, CPI, SPI |
| What-if analysis | Explore schedule alternatives |

---

## Cost-Benefit Analysis

Determines whether a project is economically justified.

### Techniques

| Technique | Formula | Decision Rule |
|---|---|---|
| **Net Present Value (NPV)** | $NPV = \sum_{t=0}^{n} \frac{B_t - C_t}{(1+r)^t}$ | NPV > 0 → proceed |
| **Return on Investment (ROI)** | $ROI = \frac{Net\ Benefits}{Total\ Costs} \times 100\%$ | Higher ROI preferred |
| **Payback Period** | Time until cumulative benefits = cumulative costs | Shorter is better |
| **Internal Rate of Return (IRR)** | Discount rate at which NPV = 0 | IRR > required rate → proceed |

### NPV Worked Example

Project costs $100,000 upfront, generates $40,000/year for 4 years. Discount rate = 10%.

| Year | Cash Flow | Discount Factor (1/(1.1)^t) | Present Value |
|---|---|---|---|
| 0 | -100,000 | 1.000 | -100,000 |
| 1 | +40,000 | 0.909 | +36,360 |
| 2 | +40,000 | 0.826 | +33,040 |
| 3 | +40,000 | 0.751 | +30,040 |
| 4 | +40,000 | 0.683 | +27,320 |
| **Total** | | | **+26,760** |

NPV = +$26,760 > 0 → project is economically justified.
