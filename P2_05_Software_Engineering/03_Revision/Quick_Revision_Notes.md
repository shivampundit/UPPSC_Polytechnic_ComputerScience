# Quick Revision Notes: Software Engineering

## 1. Introduction & Life Cycle Models

### Software Characteristics
- **Product:** Developed/engineered, not manufactured
- **Intangible:** Cannot see or touch
- **No wear-out:** Doesn't deteriorate (but becomes obsolete)
- **Custom-built:** Most software is custom, not off-the-shelf
- **Maintenance ≠ Hardware:** Fixing defects, not replacing parts

### Software Components
1. **Programs:** Executable code
2. **Documentation:** User manuals, design docs, test plans
3. **Data:** Configuration files, databases

### SDLC Models

| Model | Description | Pros | Cons | When to Use |
|-------|-------------|------|------|-------------|
| **Waterfall** | Sequential phases (Req → Design → Code → Test → Deploy) | Simple, easy to manage | Inflexible, late testing | Well-defined, stable requirements |
| **V-Model** | Verification & Validation at each level | Testing planned early | Rigid like waterfall | Safety-critical systems |
| **Iterative** | Develop in iterations, refine each cycle | Early working software | Scope creep risk | Evolving requirements |
| **Incremental** | Build in increments, add features each release | Early delivery of core | Integration overhead | Large systems with prioritized features |
| **Spiral** | Risk-driven, iterate through planning-risk analysis-development-evaluation | Risk management | Complex, expensive | High-risk projects |
| **Agile** | Iterative + incremental, short sprints (2-4 weeks) | Customer collaboration, adaptive | Needs committed customer | Rapidly changing requirements |
| **RAD** | Rapid prototyping, reusable components | Fast development | Not scalable | Small to medium, time-critical |

### Agile Manifesto Principles
- **Individuals & interactions** > processes & tools
- **Working software** > comprehensive documentation
- **Customer collaboration** > contract negotiation
- **Responding to change** > following a plan

---

## 2. Requirements Engineering

### Types of Requirements
1. **Functional:** What the system must do (features, capabilities)
   - *Example:* "System shall allow users to login with username/password"
2. **Non-Functional:** Quality attributes (performance, security, usability)
   - *Example:* "System shall respond to user queries within 2 seconds"

### Requirements Elicitation Techniques
- **Interviews:** Structured, semi-structured, unstructured
- **Questionnaires:** Large user base
- **Observation:** Watch users perform tasks
- **Prototyping:** Build throwaway prototype for feedback
- **Use Cases:** Actor-goal-scenario descriptions

### Requirements Specification
- **SRS (Software Requirements Specification):** Formal document
  - **IEEE 830 Standard** structure
  - **Characteristics:** Complete, Consistent, Unambiguous, Verifiable, Traceable

### Requirements Analysis
- **Modeling Techniques:**
  - **DFD (Data Flow Diagrams):** Data movement through system
  - **ER Diagrams:** Data relationships
  - **State Diagrams:** Object states and transitions
  - **Use Case Diagrams:** User-system interactions

### Requirements Validation
- **Reviews:** Walkthroughs, inspections
- **Prototyping:** Validate understanding
- **Test-case generation:** Can requirements be tested?

---

## 3. Software Design

### Design Principles
1. **Modularity:** Divide into independent modules
2. **Abstraction:** Hide complexity, show essentials
3. **Encapsulation:** Information hiding (data + methods together)
4. **Separation of Concerns:** Each module addresses one concern
5. **Coupling:** Low coupling (minimize dependencies between modules)
6. **Cohesion:** High cohesion (module elements strongly related)

### Design Levels
1. **Architectural Design:** System structure, components, interactions
2. **High-Level Design:** Module decomposition, interfaces
3. **Detailed Design:** Algorithms, data structures for each module

### Architectural Patterns
| Pattern | Structure | Use Case |
|---------|-----------|----------|
| **Layered** | Hierarchical layers (UI → Business → Data) | Enterprise apps, OS |
| **Client-Server** | Clients request, server provides services | Web apps, databases |
| **MVC** | Model (data) - View (UI) - Controller (logic) | Web frameworks (Django, Rails) |
| **Microservices** | Independent services, own database | Scalable, distributed systems |
| **Pipe-Filter** | Data flows through filters (transformations) | Unix pipelines, compilers |

### Coupling Types (Low → High)
1. **Data:** Modules share data (best)
2. **Stamp:** Share data structure (one module uses part)
3. **Control:** One module controls another's flow
4. **Common:** Share global data (bad)
5. **Content:** One module modifies another's internals (worst)

### Cohesion Types (Low → High)
1. **Coincidental:** Random grouping (worst)
2. **Logical:** Logically similar tasks
3. **Temporal:** Execute at same time
4. **Procedural:** Follow specific sequence
5. **Communicational:** Operate on same data
6. **Sequential:** Output of one is input to next
7. **Functional:** Single well-defined purpose (best)

### Design Notations
- **UML Diagrams:**
  - **Class Diagram:** Classes, attributes, methods, relationships
  - **Sequence Diagram:** Object interactions over time
  - **Activity Diagram:** Workflow, control flow
  - **Component Diagram:** System components and dependencies

---

## 4. Testing & Quality Assurance

### Testing Levels
1. **Unit Testing:** Individual modules/functions
2. **Integration Testing:** Module interfaces, combined behavior
3. **System Testing:** Complete integrated system
4. **Acceptance Testing:** User requirements, customer validation

### Testing Techniques

#### Black-Box Testing (Functional)
- **Equivalence Partitioning:** Divide inputs into valid/invalid classes
- **Boundary Value Analysis:** Test at boundaries (min, max, just inside/outside)
- **Decision Table:** All combinations of conditions
- **State Transition:** Test state changes

#### White-Box Testing (Structural)
- **Statement Coverage:** Execute every statement
- **Branch Coverage:** Execute every branch (if/else)
- **Path Coverage:** Execute every possible path
- **Condition Coverage:** Every condition true/false

### Testing Types
- **Functional:** Features work as specified
- **Non-Functional:** Performance, security, usability
- **Regression:** Changes didn't break existing functionality
- **Smoke:** Basic functionality works (build verification)
- **Sanity:** Specific functionality after changes

### Defect Life Cycle
```
New → Assigned → Open → Fixed → Retest → Verified → Closed
                         ↓
                      Reopened (if not fixed)
```

### Software Metrics
- **LOC (Lines of Code):** Size metric
- **Cyclomatic Complexity:** $V(G) = E - N + 2P$ (edges - nodes + 2×connected components)
  - Measures decision paths, indicates testing effort
- **Function Points:** Size based on inputs, outputs, files, interfaces
- **Defect Density:** Defects per KLOC (thousand lines of code)

### Quality Attributes
- **Correctness:** Meets requirements
- **Reliability:** Failure-free operation (MTBF - Mean Time Between Failures)
- **Usability:** Ease of use
- **Efficiency:** Resource usage (time, memory)
- **Maintainability:** Ease of change
- **Portability:** Ease of moving to different platform

---

## 5. Project Management & Estimation

### Cost Estimation Models

#### COCOMO (COnstructive COst MOdel)
- **Basic COCOMO:** $Effort = a \times (KLOC)^b$
  - **Organic:** Small team, familiar domain (a=2.4, b=1.05)
  - **Semi-detached:** Medium team, mixed experience (a=3.0, b=1.12)
  - **Embedded:** Complex, strict constraints (a=3.6, b=1.20)
- **Effort in person-months, Duration in months**

#### Function Point Analysis
1. Count: External Inputs, Outputs, Inquiries, Files, Interfaces
2. Assign complexity weights (Simple/Average/Complex)
3. Calculate Unadjusted Function Points (UFP)
4. Apply complexity adjustment factor → Final FP
5. Estimate effort, cost from FP

### Scheduling
- **Gantt Chart:** Visual timeline showing task durations, overlaps
- **PERT (Program Evaluation Review Technique):**
  - **Three estimates:** Optimistic (a), Most likely (m), Pessimistic (b)
  - **Expected time:** $t_e = \frac{a + 4m + b}{6}$
  - **Variance:** $\sigma² = \left(\frac{b-a}{6}\right)²$
- **CPM (Critical Path Method):**
  - **Critical Path:** Longest path, determines project duration
  - **Slack time:** Difference between latest and earliest start time
  - Zero slack tasks are on critical path

### Risk Management
1. **Identify Risks:** Brainstorm potential risks
2. **Analyze:** Probability × Impact → Risk Exposure
3. **Plan:** Avoidance, Mitigation, Transfer, Acceptance
4. **Monitor:** Track risks, trigger contingency plans

---

## 6. Maintenance & Configuration Management

### Types of Maintenance
| Type | % of Effort | Description | Example |
|------|-------------|-------------|---------|
| **Corrective** | 20% | Fix defects | Bug fix after release |
| **Adaptive** | 25% | Adapt to environment changes | OS upgrade support |
| **Perfective** | 50% | Enhance functionality, performance | Add new feature |
| **Preventive** | 5% | Prevent future problems | Code refactoring |

### Lehman's Laws of Software Evolution
1. **Continuing Change:** System must evolve or become less useful
2. **Increasing Complexity:** Complexity increases unless work done to reduce it
3. **Self-Regulation:** Evolution process is self-regulating (statistically predictable)

### Configuration Management
- **Version Control:** Track changes (Git, SVN)
- **Baseline:** Approved snapshot of software at a point in time
- **Change Control:** Formal process to approve changes
- **Build Management:** Automated compilation, integration (CI/CD)

### Software Configuration Items (SCI)
- Source code, documentation, test cases, build scripts, configuration files

---

## 7. Standards & IEEE Documents

### Software Standards
- **ISO 9001:** Quality management system
- **ISO/IEC 12207:** Software life cycle processes
- **CMMI (Capability Maturity Model Integration):** 5 maturity levels
  1. Initial (ad hoc)
  2. Managed (project-level)
  3. Defined (organization-level)
  4. Quantitatively Managed (metrics)
  5. Optimizing (continuous improvement)

### IEEE Standards
- **IEEE 830:** SRS (Requirements Specification)
- **IEEE 829:** Software Test Documentation
- **IEEE 1016:** Software Design Description
- **IEEE 12207:** Software Life Cycle Processes

### Documentation Types
1. **User Documentation:** User manuals, help files
2. **System Documentation:** Design docs, architecture, API docs
3. **Process Documentation:** Development process, standards, procedures

### Code Reviews
- **Walkthrough:** Informal, author presents
- **Inspection:** Formal, roles assigned (moderator, reader, recorder)
- **Pair Programming:** Two developers, one writes, one reviews

---

## Quick Reference Formulas

### COCOMO
- **Effort (PM):** $E = a \times (KLOC)^b$
- **Duration (months):** $D = c \times E^d$
- **Average Team Size:** $N = E / D$

### PERT
- **Expected Time:** $t_e = \frac{a + 4m + b}{6}$
- **Standard Deviation:** $\sigma = \frac{b - a}{6}$

### Cyclomatic Complexity
- $V(G) = E - N + 2P$ (usually P=1)
- $V(G) = \text{Number of decision points} + 1$

### Defect Metrics
- **Defect Density:** $\frac{\text{Total Defects}}{\text{KLOC}}$
- **Defect Removal Efficiency:** $\frac{\text{Defects found before release}}{\text{Total defects}} \times 100\%$

---

## Exam Tips
- ✅ **SDLC Models:** Know when to use each (requirements stability is key)
- ✅ **Coupling vs Cohesion:** Low coupling + High cohesion = good design
- ✅ **Testing Levels:** Unit → Integration → System → Acceptance (remember order)
- ✅ **COCOMO:** Understand how team size, complexity affect estimates
- ✅ **Critical Path:** Practice PERT/CPM network diagrams
- ✅ **Maintenance types:** Perfective is largest (50%)
- ✅ **IEEE Standards:** Know key standards (830 for SRS, 829 for Test)

---

**Key Takeaway:** Software Engineering = **Process + Principles + Practice**
- Process: SDLC models, methodologies
- Principles: Modularity, abstraction, coupling/cohesion
- Practice: Testing, reviews, metrics, documentation
