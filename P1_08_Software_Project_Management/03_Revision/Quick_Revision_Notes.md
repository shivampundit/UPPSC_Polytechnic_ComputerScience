# Quick Revision Notes: Software Project Management

## 1. SPM Fundamentals & Life Cycles

### What is SPM?
**Application of knowledge, skills, tools, and techniques** to project activities to meet requirements

### Project Characteristics
- **Temporary:** Definite beginning and end
- **Unique:** Not routine operation
- **Progressive Elaboration:** Developed in steps
- **Constrained:** Time, cost, scope (iron triangle)

### Project vs Product Life Cycle
| Aspect | Project Life Cycle | Product Life Cycle |
|--------|-------------------|-------------------|
| **Duration** | Limited (project ends) | Extended (years/decades) |
| **Phases** | Initiation → Planning → Execution → Closure | Introduction → Growth → Maturity → Decline |
| **Focus** | Deliver product | Market performance |
| **Example** | Building software v1.0 | Software's market lifetime |

### Software Life Cycle Models (SDLC)
| Model | Approach | Pros | Cons | When to Use |
|-------|----------|------|------|-------------|
| **Waterfall** | Sequential phases | Simple, structured | Inflexible, late testing | Stable requirements |
| **V-Model** | Testing-oriented waterfall | Early test planning | Still rigid | Safety-critical systems |
| **Incremental** | Build in increments | Early delivery | Integration overhead | Large projects |
| **Iterative** | Refine through iterations | Flexible, evolving | Scope creep | Unclear requirements |
| **Spiral** | Risk-driven iterations | Risk management | Complex, expensive | High-risk projects |
| **Agile** | Short sprints, adaptive | Customer focus, fast | Needs discipline | Changing requirements |
| **DevOps** | Continuous delivery | Fast releases, automation | Culture change needed | Modern web apps |

### Project Management Triangle
```
      Scope
       /\
      /  \
     /    \
  Time────Cost

Change one → Affects others
```

### Stakeholders
- **Sponsor:** Funds project
- **Project Manager:** Plans, executes, monitors
- **Team:** Developers, testers, designers
- **Customer/Users:** Requirements, acceptance
- **Management:** Strategic oversight

---

## 2. Estimation & COCOMO

### Why Estimate?
- **Planning:** Schedule, resources, budget
- **Tracking:** Compare actual vs estimated
- **Bidding:** Competitive proposals

### Estimation Factors
- **Size:** Code lines, function points, features
- **Complexity:** Algorithm difficulty, integration
- **Process:** Methodology, tools, experience
- **People:** Team size, skills, communication

### Estimation Techniques

#### 1. Expert Judgment
- **Method:** Consult experienced individuals
- **Pros:** Fast, uses domain knowledge
- **Cons:** Subjective, bias

#### 2. Analogous Estimation
- **Method:** Compare with similar past projects
- **Pros:** Historical data, reasonable
- **Cons:** Needs comparable projects

#### 3. Parametric Estimation
- **Method:** Mathematical model (e.g., COCOMO)
- **Pros:** Objective, repeatable
- **Cons:** Needs accurate parameters

#### 4. Three-Point Estimation (PERT)
```
Optimistic (a), Most Likely (m), Pessimistic (b)

Expected Time (tE) = (a + 4m + b) / 6
Standard Deviation (σ) = (b - a) / 6
Variance (σ²) = [(b - a) / 6]²
```

**Example:**
- a = 10 days, m = 15 days, b = 26 days
- tE = (10 + 4×15 + 26) / 6 = 16 days
- σ = (26 - 10) / 6 = 2.67 days

### COCOMO (COnstructive COst MOdel)

#### COCOMO Levels
1. **Basic:** Quick, rough estimate
2. **Intermediate:** Adjust for cost drivers
3. **Detailed:** Phase-level estimation

#### Basic COCOMO
```
Effort (E) = a × (KLOC)^b  person-months
Time (D) = c × E^d  months
People (N) = E / D  persons
```

| Project Type | a | b | c | d | Description |
|--------------|---|---|---|---|-------------|
| **Organic** | 2.4 | 1.05 | 2.5 | 0.38 | Small team, familiar domain, low complexity |
| **Semi-detached** | 3.0 | 1.12 | 2.5 | 0.35 | Medium team, mixed experience, moderate complexity |
| **Embedded** | 3.6 | 1.20 | 2.5 | 0.32 | Large team, complex, strict constraints (real-time, embedded) |

**Example:**
- **Project:** 32 KLOC, Organic mode
- **Effort:** E = 2.4 × (32)^1.05 = 2.4 × 36.8 = 88.3 PM
- **Time:** D = 2.5 × (88.3)^0.38 = 2.5 × 6.1 = 15.3 months
- **People:** N = 88.3 / 15.3 = 5.8 ≈ 6 persons

#### Intermediate COCOMO
**Adjusts effort** using 15 cost drivers (product, hardware, personnel, project)
```
E = a × (KLOC)^b × EAF
EAF = Effort Adjustment Factor (product of multipliers)
```

**Cost Drivers Examples:**
- **RELY (Reliability):** Very Low (0.75) to Very High (1.40)
- **CPLX (Complexity):** Very Low (0.70) to Extra High (1.65)
- **ACAP (Analyst Capability):** Very Low (1.46) to Very High (0.71)

### Function Point Analysis (FPA)
**Size measure based on functionality** (not code)

**Steps:**
1. **Count components:**
   - External Inputs (EI)
   - External Outputs (EO)
   - External Inquiries (EQ)
   - Internal Logical Files (ILF)
   - External Interface Files (EIF)
2. **Assign complexity:** Simple, Average, Complex (weights)
3. **Calculate UFP:** Unadjusted Function Points
4. **Adjust:** Value Adjustment Factor (14 general characteristics)
5. **Calculate FP:** UFP × (0.65 + 0.01 × Σ complexity factors)

**Productivity:** FP / Effort (FP per PM)
**Comparison:** Language-independent (unlike LOC)

---

## 3. Scheduling: PERT, CPM, Gantt

### Scheduling Goals
- **Task sequence:** Dependencies, order
- **Resource allocation:** Who does what
- **Duration:** Start/end dates
- **Milestones:** Key checkpoints

### Gantt Chart
**Visual timeline** showing task durations, overlaps

```
Task      | Jan | Feb | Mar | Apr |
----------|-----|-----|-----|-----|
Req       |████ |     |     |     |
Design    |  ███|███  |     |     |
Code      |     |  ███|████ |     |
Test      |     |     |  ███|████ |
```

**Pros:** Simple, visual, easy to communicate
**Cons:** Doesn't show dependencies clearly

### Network Diagrams

#### PERT (Program Evaluation and Review Technique)
- **Activity-on-arrow (AOA):** Activities on arrows, events on nodes
- **Handles uncertainty:** Three-point estimates
- **Critical path:** Longest path (determines project duration)

#### CPM (Critical Path Method)
- **Activity-on-node (AON):** Activities on nodes, dependencies on arrows
- **Deterministic:** Single time estimate per activity
- **Critical path:** Zero slack activities

### Network Diagram Calculations

**Forward Pass (Earliest times):**
```
ES (Early Start) = max(EF of predecessors)
EF (Early Finish) = ES + Duration
```

**Backward Pass (Latest times):**
```
LF (Late Finish) = min(LS of successors)
LS (Late Start) = LF - Duration
```

**Slack (Float):**
```
Slack = LS - ES  (or LF - EF)
Slack = 0 → Critical activity
```

**Example Network:**
```
    A(3)
   /    \
Start    End
   \    /
    B(5)

ES: Start=0, A=0, B=0, End=5
EF: A=3, B=5, End=5
LS: Start=0, A=2, B=0, End=5
LF: A=5, B=5, End=5
Slack: A=2, B=0 → B is critical
Critical Path: Start → B → End (5 days)
```

### Crashing
**Reduce project duration** by adding resources to critical path activities
- **Cost-slope:** Cost increase per time unit reduced
- **Crash least expensive critical activities first**

---

## 4. Risk Management

### What is Risk?
**Uncertain event** that, if occurs, affects project objectives (negatively or positively)

### Risk vs Issue
- **Risk:** May happen (future)
- **Issue:** Has happened (present)

### Risk Management Process
```
1. Identify → 2. Analyze → 3. Plan Response → 4. Monitor & Control
```

### 1. Risk Identification
**Techniques:**
- **Brainstorming:** Team generates ideas
- **Checklists:** Past project risks
- **Interviews:** Expert input
- **SWOT:** Strengths, Weaknesses, Opportunities, Threats

**Common Risks:**
- **Technical:** New technology, complexity
- **Schedule:** Unrealistic deadlines
- **Resource:** Key person leaves
- **Requirements:** Unclear, changing
- **External:** Vendor delays, market changes

### 2. Risk Analysis

#### Qualitative Analysis
**Risk Exposure (RE) = Probability × Impact**

| Probability | Impact | Risk Exposure |
|-------------|--------|---------------|
| High (0.7) | High (8) | 5.6 (High) |
| Medium (0.5) | Medium (5) | 2.5 (Medium) |
| Low (0.2) | Low (3) | 0.6 (Low) |

**Risk Matrix:**
```
Impact ↑
High   │ M  H  H
Medium │ L  M  H
Low    │ L  L  M
       └─────────→ Probability
       Low Med High
```

#### Quantitative Analysis
- **Expected Monetary Value (EMV):** Probability × Cost
- **Decision Trees:** Compare alternatives
- **Monte Carlo Simulation:** Run many scenarios

### 3. Risk Response Planning

| Strategy | Description | Example |
|----------|-------------|---------|
| **Avoid** | Eliminate risk (change plan) | Use proven technology |
| **Mitigate** | Reduce probability/impact | Train team, add testing |
| **Transfer** | Shift to third party | Insurance, outsourcing |
| **Accept** | Acknowledge, don't act | Low-priority risks |
| **Exploit** | Ensure positive risk occurs | Proactive for opportunities |

### 4. Risk Monitoring
- **Risk Register:** Track all risks (ID, description, owner, status)
- **Trigger Conditions:** Indicators risk occurring
- **Contingency Plans:** Actions if risk materializes
- **Regular Reviews:** Update probabilities, impacts

---

## 5. Quality, Metrics & Testing

### Quality Dimensions
- **Functionality:** Meets requirements
- **Reliability:** Failure-free operation
- **Usability:** Easy to use
- **Efficiency:** Resource usage (time, memory)
- **Maintainability:** Easy to change
- **Portability:** Runs on different platforms

### Quality Assurance (QA) vs Quality Control (QC)
- **QA:** Process-oriented, prevent defects (reviews, standards, training)
- **QC:** Product-oriented, detect defects (testing, inspections)

### Software Metrics

#### Size Metrics
- **LOC (Lines of Code):** Count source lines
- **Function Points:** Functional size (language-independent)

#### Complexity Metrics
- **Cyclomatic Complexity (CC):**
  ```
  CC = E - N + 2P
  where:
    E = edges (control flow)
    N = nodes (statements)
    P = connected components (usually 1)
  
  Or: CC = Number of decision nodes + 1
  ```
  - CC 1-10: Simple, low risk
  - CC 11-20: Moderate complexity
  - CC 21-50: Complex, high risk
  - CC > 50: Untestable, refactor

#### Quality Metrics
- **Defect Density:** Defects per KLOC
- **Defect Removal Efficiency (DRE):**
  ```
  DRE = (Defects found before release / Total defects) × 100%
  ```
- **Mean Time Between Failures (MTBF):** Reliability
- **Mean Time To Repair (MTTR):** Maintainability

#### Productivity Metrics
- **LOC per person-month**
- **Function Points per person-month**

### Testing
- **Unit → Integration → System → Acceptance**
- **Alpha Testing:** Internal (developers/QA)
- **Beta Testing:** External (select users)

---

## 6. Configuration & Change Management

### Configuration Management (CM)
**Systematic handling** of changes to maintain integrity

### CM Activities
1. **Configuration Identification:** What to control (code, docs, test cases)
2. **Version Control:** Track changes (Git, SVN)
3. **Change Control:** Approve/reject changes
4. **Configuration Status Accounting:** Track status
5. **Configuration Audit:** Verify correctness

### Software Configuration Items (SCI)
- Source code, executables
- Documentation (design, user manuals)
- Test plans, test cases
- Build scripts, configuration files

### Baseline
**Approved version** at a point in time
- **Changes require formal approval** after baseline

### Version Control Concepts
- **Repository:** Central storage
- **Commit:** Save changes with message
- **Branch:** Parallel development line
- **Merge:** Combine branches
- **Tag:** Mark specific version (e.g., v1.0)
- **Conflict:** Same file changed in different ways

### Change Management Process
```
1. Change Request
2. Evaluate Impact (cost, schedule, risk)
3. Approve/Reject (Change Control Board)
4. Implement Change
5. Verify Change
6. Close Request
```

---

## 7. Team Management & Communication

### Team Organization Structures

| Structure | Description | Pros | Cons |
|-----------|-------------|------|------|
| **Democratic** | No permanent leader, consensus | High morale, creativity | Slow decisions |
| **Chief Programmer** | Strong leader, librarian support | Clear direction | Single point of failure |
| **Hierarchical** | Manager → leads → developers | Scalable, clear chain | Bureaucratic |
| **Matrix** | Report to project manager + functional manager | Flexible resources | Dual reporting conflict |
| **Agile/Scrum** | Self-organizing teams | Adaptive, empowered | Needs maturity |

### Team Roles (Scrum Example)
- **Product Owner:** Defines features, priorities
- **Scrum Master:** Facilitates process, removes impediments
- **Development Team:** Self-organizing, cross-functional

### Team Performance Stages (Tuckman)
1. **Forming:** Orientation, getting to know
2. **Storming:** Conflict, competition
3. **Norming:** Cohesion, establish norms
4. **Performing:** Effective, productive
5. **Adjourning:** Dissolution (project end)

### Communication
- **Formal:** Reports, meetings, emails
- **Informal:** Hallway conversations, chats
- **Vertical:** Up/down hierarchy
- **Horizontal:** Peer-to-peer

**Communication Channels:** $n(n-1)/2$ for $n$ people
- 5 people: 10 channels
- 10 people: 45 channels (complexity!)

### Motivation Theories
- **Maslow's Hierarchy:** Physiological → Safety → Social → Esteem → Self-actualization
- **Herzberg's Two-Factor:** Motivators (achievement, recognition) vs Hygiene factors (salary, working conditions)
- **McGregor's Theory X/Y:** X (lazy, need control) vs Y (self-motivated, creative)

---

## 8. Monitoring, EVM & Project Closure

### Monitoring & Control
**Compare actual vs planned**, take corrective action

**Key Activities:**
- **Track progress:** Milestones, deliverables
- **Measure performance:** Earned Value Analysis
- **Identify variances:** Schedule, cost, scope
- **Take corrective action:** Replan, add resources

### Earned Value Management (EVM)
**Integrates scope, schedule, cost** to measure performance

#### EVM Terminology
| Term | Symbol | Description |
|------|--------|-------------|
| **Planned Value** | PV (BCWS) | Budgeted cost of work scheduled (planned) |
| **Earned Value** | EV (BCWP) | Budgeted cost of work performed (completed) |
| **Actual Cost** | AC (ACWP) | Actual cost of work performed (spent) |
| **Budget at Completion** | BAC | Total budget |

#### EVM Variances
```
Cost Variance (CV) = EV - AC
  Positive = Under budget
  Negative = Over budget

Schedule Variance (SV) = EV - PV
  Positive = Ahead of schedule
  Negative = Behind schedule
```

#### EVM Performance Indices
```
Cost Performance Index (CPI) = EV / AC
  > 1: Under budget (good)
  < 1: Over budget (bad)

Schedule Performance Index (SPI) = EV / PV
  > 1: Ahead (good)
  < 1: Behind (bad)
```

#### EVM Forecasting
```
Estimate at Completion (EAC) = BAC / CPI
  (assumes future performance like past)

Estimate to Complete (ETC) = EAC - AC
  (cost to finish)

Variance at Completion (VAC) = BAC - EAC
  (expected variance)
```

**Example:**
- BAC = $100,000, PV = $40,000, EV = $35,000, AC = $38,000
- CV = 35,000 - 38,000 = -$3,000 (over budget)
- SV = 35,000 - 40,000 = -$5,000 (behind schedule)
- CPI = 35,000 / 38,000 = 0.92 (for every $1 spent, get $0.92 value)
- SPI = 35,000 / 40,000 = 0.88 (88% of planned work done)
- EAC = 100,000 / 0.92 = $108,696 (projected final cost)
- VAC = 100,000 - 108,696 = -$8,696 (expected overrun)

### Project Closure
**Formal end** of project

**Activities:**
1. **Administrative Closure:**
   - Final reports, documentation
   - Contract closure (vendor payments)
   - Release resources
2. **Financial Closure:**
   - Final budget reconciliation
   - Close accounts
3. **Lessons Learned:**
   - What went well?
   - What went wrong?
   - Recommendations for future
4. **Celebration:**
   - Recognize team contributions

---

## Quick Reference Formulas

### PERT
```
tE = (a + 4m + b) / 6
σ = (b - a) / 6
σ² = [(b - a) / 6]²
```

### COCOMO (Basic)
```
E = a × (KLOC)^b  (person-months)
D = c × E^d  (months)
N = E / D  (persons)
```

### Network Diagram
```
ES = max(EF of predecessors)
EF = ES + Duration
LF = min(LS of successors)
LS = LF - Duration
Slack = LS - ES = LF - EF
```

### EVM
```
CV = EV - AC
SV = EV - PV
CPI = EV / AC
SPI = EV / PV
EAC = BAC / CPI
ETC = EAC - AC
VAC = BAC - EAC
```

---

## Exam Tips
- ✅ **COCOMO:** Memorize a,b,c,d values for organic/semi-detached/embedded
- ✅ **PERT:** Calculate tE and σ from three-point estimates
- ✅ **Critical Path:** Find ES, EF, LS, LF, Slack; identify critical path
- ✅ **Risk Matrix:** Calculate Risk Exposure (Probability × Impact)
- ✅ **Cyclomatic Complexity:** Calculate from control flow graph or decision nodes
- ✅ **EVM:** Calculate CV, SV, CPI, SPI, EAC; interpret results
- ✅ **Communication Channels:** $n(n-1)/2$ formula
- ✅ **SDLC Models:** Know when to use each model
- ✅ **Team Stages:** Forming → Storming → Norming → Performing → Adjourning

---

**Key Takeaway:** SPM = **Planning + Estimation + Scheduling + Risk + Monitoring**
- Plan: Define scope, objectives, deliverables
- Estimate: Size (FP, LOC), Effort (COCOMO), Duration (PERT)
- Schedule: Gantt, PERT/CPM, Critical Path
- Risk: Identify, analyze, plan responses, monitor
- Monitor: Track progress, EVM metrics, take corrective action
- Close: Lessons learned, celebrate success
