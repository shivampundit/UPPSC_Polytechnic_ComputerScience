# Chapter 4: Coding Issues and Software Construction

## Coding Standards and Practices

Coding is the translation of detailed design into source code. While often considered "just programming," systematic coding practices significantly affect software quality, maintainability, and defect rates.

### Coding Standards vs. Guidelines

| Aspect | Standards (Mandatory) | Guidelines (Recommended) |
|---|---|---|
| Naming conventions | `camelCase` for variables, `PascalCase` for classes | Prefer descriptive names over abbreviations |
| Indentation | 4 spaces (no tabs) | Align continuation lines |
| File organization | One class per file, standard header | Group related classes in packages |
| Error handling | All exceptions must be caught or declared | Log exceptions with context |
| Documentation | Public APIs must have doc comments | Internal functions should have brief comments for non-obvious logic |

### Code Quality Metrics

| Metric | Description | Target |
|---|---|---|
| **Cyclomatic complexity** (McCabe) | Number of independent paths through code: $V(G) = E - N + 2P$ | ≤ 10 per function |
| **Lines of code (LOC)** | Physical or logical lines | Function: ≤ 50 LOC |
| **Halstead metrics** | Volume, difficulty, effort based on operators/operands | Difficulty < 30 |
| **Maintainability Index** | Composite of Halstead, cyclomatic, LOC | > 65 (good) |
| **Code coverage** | % of code executed by tests | > 80% |
| **Coupling Between Objects (CBO)** | Number of classes a class depends on | ≤ 7 |
| **Depth of Inheritance Tree (DIT)** | Levels in inheritance hierarchy | ≤ 5 |

### Cyclomatic Complexity Example

For a control flow graph with E edges, N nodes, and P connected components:

$$V(G) = E - N + 2P$$

```
Example function flow:
    ┌──→ [1: Start] ──→ [2: if] ──→ [3: then] ──→ [5: end]
    │                      │                         ↑
    │                      └──→ [4: else] ──────────┘

E = 5, N = 5, P = 1
V(G) = 5 - 5 + 2(1) = 2
```

Two independent paths: (1→2→3→5) and (1→2→4→5), confirmed by $V(G) = 2$.

---

## Structured Programming

Structured programming uses only three control structures to create clear, provable programs:

| Structure | Description | Diagram |
|---|---|---|
| **Sequence** | Execute statements in order | A → B → C |
| **Selection** | Choose based on condition | if-then-else, switch |
| **Iteration** | Repeat while condition holds | while, for, do-while |

Böhm and Jacopini (1966) proved these three structures are sufficient to express any computable algorithm. **No goto statements needed.**

### Structured Programming Benefits

- Single entry, single exit for each construct — easier to reason about
- Facilitates formal verification and testing
- Reduces complexity, improves readability

---

## Code Review and Inspection

### Review Types

| Type | Formality | Participants | Defect Detection |
|---|---|---|---|
| **Inspection** (Fagan) | High — defined roles, checklists, metrics | Moderator, author, reviewers, scribe | Highest (60-90% of defects) |
| **Walkthrough** | Medium — author presents code | Author leads, team reviews | Moderate |
| **Peer review** | Low-Medium — colleague reviews | Two developers | Good for logical errors |
| **Pair programming** | Continuous — real-time review | Two developers at one machine | Prevents defects in real-time |

### Fagan Inspection Process

```
Planning → Overview → Preparation → Inspection Meeting → Rework → Follow-up
```

- **Inspection rate:** ~150 LOC/hour for detailed inspection
- **Typical defect density found:** 5–15 defects per KLOC
- **ROI:** $1 spent on inspection saves $10–$100 in later testing/maintenance

---

## Refactoring

Refactoring is restructuring existing code without changing its external behavior to improve internal quality.

### Common Refactoring Techniques

| Refactoring | Problem | Solution |
|---|---|---|
| Extract Method | Long method doing too much | Break into smaller, named methods |
| Rename Variable/Method | Unclear naming | Use intention-revealing names |
| Replace Magic Number | Hard-coded literal values | Define named constants |
| Move Method | Method uses another class's data more than its own | Move to the class it belongs to |
| Replace Conditional with Polymorphism | Complex switch/if chains on type | Use inheritance and virtual methods |
| Introduce Parameter Object | Method has too many parameters | Group related parameters into an object |
| Extract Class | Class has too many responsibilities | Split into focused classes |

### Code Smells (indicators that refactoring is needed)

| Smell | Description |
|---|---|
| Long Method | Method is too long (> 20–30 lines) |
| Large Class | Class has too many fields/methods |
| Feature Envy | Method uses another class's data excessively |
| Data Clumps | Same group of data items appears together repeatedly |
| Duplicated Code | Same or similar code in multiple places |
| Shotgun Surgery | One change requires modifying many classes |
| Divergent Change | One class changed for multiple different reasons |
| Primitive Obsession | Overuse of primitives instead of small objects |

---

## Defensive Programming

| Technique | Description |
|---|---|
| Input validation | Check all external inputs for type, range, format |
| Assertions | Verify assumptions during development |
| Error handling | Use exceptions; never silently ignore errors |
| Boundary checking | Validate array indices, buffer sizes |
| Null checking | Guard against null/undefined references |

---

## Version Control and Configuration Management

### Version Control Concepts

| Concept | Description |
|---|---|
| Repository | Central store of all versioned artifacts |
| Commit | Snapshot of changes with description |
| Branch | Parallel line of development |
| Merge | Combine changes from different branches |
| Tag | Named marker for a specific version (e.g., v1.0) |
| Conflict | Overlapping changes that require manual resolution |

### Branching Strategies

```
main ─────●────────●──────────●──────── (stable releases)
           \      / \        /
  develop   ●──●●    ●──●──●           (integration branch)
              \  /      \
  feature-X    ●●        ●──●          (feature branches)
```

**Git Flow:** main + develop + feature + release + hotfix branches
**Trunk-Based Development:** Short-lived branches merged frequently to main
**GitHub Flow:** main + feature branches with pull requests

### Configuration Management Items

| Item | Examples |
|---|---|
| Source code | All .java, .py, .cpp files |
| Documents | SRS, SDD, test plans |
| Build scripts | Makefiles, CI/CD pipelines |
| Test artifacts | Test cases, test data, test results |
| Environment config | Configuration files, deployment scripts |
| Third-party components | Libraries, frameworks |

---

## Build and Integration Practices

### Continuous Integration (CI)

```
Developer commits → Build triggered → Compile → Run tests → Report results
                                                    │
                                        ┌───────────┼───────────┐
                                        │           │           │
                                    Unit tests  Integration  Static
                                                  tests     analysis
```

**CI Rules:** Maintain a single source repository, automate the build, make the build self-testing, every commit triggers a build, keep the build fast.

### Technical Debt

Technical debt is the implied cost of future rework caused by choosing expedient solutions over better approaches. Like financial debt, it accrues "interest" — the longer it persists, the more expensive it becomes to fix.

| Type | Example | Impact |
|---|---|---|
| Deliberate/Prudent | "Ship now, refactor later" (known shortcuts) | Manageable if tracked |
| Inadvertent/Reckless | "What's a design pattern?" | Accumulates silently |
| Code debt | Duplicated code, poor naming | Maintenance difficulty |
| Architecture debt | Monolith when microservices needed | Scalability limits |
| Test debt | Insufficient test coverage | Undetected regressions |
