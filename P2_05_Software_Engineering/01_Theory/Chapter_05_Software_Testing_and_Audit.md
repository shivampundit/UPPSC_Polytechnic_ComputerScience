# Chapter 5: Software Testing and Audit

## Fundamentals of Software Testing

Testing is the process of executing a program with the intent of finding defects (Myers, 1979). A successful test is one that reveals a bug.

### Testing Terminology

| Term | Definition |
|---|---|
| **Error** | Human mistake in reasoning or coding |
| **Fault (Bug/Defect)** | Manifestation of an error in the software |
| **Failure** | Observable deviation from expected behavior during execution |
| **Test case** | Set of inputs, execution conditions, and expected outputs |
| **Test suite** | Collection of test cases |
| **Test oracle** | Mechanism to determine expected output for a given input |

### Testing Principles

1. **Testing shows the presence of defects**, not their absence (Dijkstra)
2. **Exhaustive testing is impossible** — must use sampling strategies
3. **Early testing** — start as early as possible (shift-left)
4. **Defect clustering** — a small number of modules contain most defects (Pareto principle)
5. **Pesticide paradox** — repeated tests stop finding new bugs; revise test cases
6. **Testing is context-dependent** — safety-critical software needs different testing than e-commerce
7. **Absence-of-errors fallacy** — bug-free software is useless if it doesn't meet requirements

---

## Testing Levels

```
          ┌─────────────────────────────┐
          │     Acceptance Testing       │  ← Does it satisfy business needs?
          ├─────────────────────────────┤
          │      System Testing          │  ← Does the complete system work?
          ├─────────────────────────────┤
          │    Integration Testing       │  ← Do modules work together?
          ├─────────────────────────────┤
          │       Unit Testing           │  ← Does each module work alone?
          └─────────────────────────────┘
```

| Level | Scope | Performed By | Defects Found |
|---|---|---|---|
| **Unit** | Individual functions/methods/classes | Developers | Logic errors, boundary errors |
| **Integration** | Interfaces between modules | Developers/Testers | Interface mismatches, data flow errors |
| **System** | Complete integrated system | Independent test team | Missing functionality, performance issues |
| **Acceptance** | System in user's environment | Users/Clients | Requirements not met, usability issues |

### Integration Testing Strategies

| Strategy | Description | Pros | Cons |
|---|---|---|---|
| **Big Bang** | Integrate all modules at once, test | Simple | Hard to isolate defects |
| **Top-Down** | Integrate from top of hierarchy using stubs | Early demonstration of major functions | Stubs needed; low-level tested late |
| **Bottom-Up** | Integrate from bottom using drivers | Low-level modules tested early | Drivers needed; no early system demo |
| **Sandwich** | Combine top-down and bottom-up | Balance of both approaches | Complex to plan |

```
Top-Down (stubs replace lower modules):

     [Main] ← already tested
      / \
   [A]   [B] ← test with stubs for C, D
   / \     \
 [C] [D]   [E] ← integrate and test last

Bottom-Up (drivers simulate upper modules):

 [C] [D]   [E] ← test first
   \ /       |
   [A]     [B] ← integrate with drivers for Main
      \   /
     [Main] ← integrate and test last
```

---

## White-Box Testing (Structural Testing)

Derives test cases from internal program structure. Tester has access to source code.

### Basis Path Testing (McCabe)

Steps:
1. Draw the control flow graph
2. Calculate cyclomatic complexity: $V(G) = E - N + 2$
3. Determine a basis set of independent paths
4. Design test cases to execute each path

### Statement Coverage

Every statement executed at least once. **Weakest structural criterion.**

### Branch Coverage (Decision Coverage)

Every branch (true/false) of every decision point executed at least once. Subsumes statement coverage.

### Condition Coverage

Each individual Boolean sub-expression evaluated to both true and false.

### Path Coverage

Every possible path through the program executed. **Strongest criterion but usually infeasible** due to loops creating infinite paths.

### Coverage Hierarchy

```
Path Coverage
     ⊃
Condition/Decision Coverage (MC/DC)
     ⊃
Branch (Decision) Coverage
     ⊃
Statement Coverage
```

### Loop Testing

| Loop Type | Test Cases |
|---|---|
| Simple loop (n iterations max) | 0, 1, 2, m (mid), n-1, n, n+1 iterations |
| Nested loops | Test inner loop across range while holding outer at minimum; work outward |
| Concatenated loops | Independent: test like simple; Dependent: treat like nested |

---

## Black-Box Testing (Functional Testing)

Derives test cases from requirements and specifications without knowledge of internal code.

### Equivalence Partitioning

Divide input domain into equivalence classes. Select one test case from each class.

| Input | Valid Classes | Invalid Classes |
|---|---|---|
| Age (1–120) | {1–120} | {< 1}, {> 120} |
| Color (Red, Green, Blue) | {Red}, {Green}, {Blue} | {any other string} |
| Quantity (integer, 1–99) | {1–99} | {< 1}, {> 99}, {non-integer} |

### Boundary Value Analysis (BVA)

Test at and around boundaries of equivalence classes. For range [a, b], test: a-1, a, a+1, b-1, b, b+1.

| Input Range | BVA Test Values |
|---|---|
| 1 ≤ x ≤ 100 | 0, 1, 2, 99, 100, 101 |
| Password 6–12 chars | 5, 6, 7, 11, 12, 13 chars |

### Decision Table Testing

Systematically tests combinations of conditions.

| | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|
| Condition 1: Premium member? | T | T | F | F |
| Condition 2: Order > $100? | T | F | T | F |
| Action: Free shipping | ✓ | ✓ | ✓ | ✗ |
| Action: 10% discount | ✓ | ✗ | ✗ | ✗ |

### State Transition Testing

Tests system behavior based on state changes triggered by events.

```
            password correct
  Locked ──────────────────→ Active
    ↑                          │
    │ 3 failed attempts        │ timeout
    │                          ▼
    └─────────────────── Inactive
```

### Use Case Testing

Derive test cases from use case scenarios — main flow, alternate flows, and exception flows.

---

## Specialized Testing Types

| Type | Purpose | Approach |
|---|---|---|
| **Performance** | Verify speed, throughput, resource usage | Load testing, stress testing |
| **Load testing** | Behavior under expected load | Simulate normal user count |
| **Stress testing** | Behavior beyond maximum load | Overload system to find breaking point |
| **Security testing** | Find vulnerabilities | Penetration testing, vulnerability scanning |
| **Usability testing** | Evaluate user experience | Real users perform tasks, observe difficulty |
| **Regression testing** | Ensure changes don't break existing features | Re-run existing test suite |
| **Smoke testing** | Verify basic functionality works | Quick shallow test after build |
| **Sanity testing** | Verify specific fix works | Focused test on changed area |
| **Alpha testing** | In-house testing by developers/testers | Developer's site, controlled environment |
| **Beta testing** | Testing by actual users | User's site, real environment |

### Regression Testing Strategies

| Strategy | Description |
|---|---|
| Retest all | Run entire test suite (expensive but thorough) |
| Selective | Run only tests affected by changes |
| Prioritized | Run highest-priority tests first |
| Automated | Use test automation for efficiency |

---

## Software Audit

A software audit is an independent examination of software products and processes to assess compliance with standards, guidelines, specifications, and procedures.

### Types of Audits

| Audit Type | Focus | Conducted By |
|---|---|---|
| **Process audit** | Compliance with defined processes | SQA team |
| **Product audit** | Compliance with requirements and standards | Independent auditors |
| **Configuration audit** | Correctness and completeness of configuration items | CM team |
| **Functional audit** | All requirements implemented and tested | QA team |
| **Physical audit** | Design documentation matches code as built | QA team |

### IEEE 1028: Software Reviews and Audits

```
Audit Process:
Plan → Prepare → Examine → Report → Follow-up
```

**Audit report contents:**
- Audit scope and objectives
- Standards/criteria used
- Findings (conformances and non-conformances)
- Severity classification of non-conformances
- Corrective action recommendations
- Follow-up schedule

### Functional Configuration Audit (FCA) vs. Physical Configuration Audit (PCA)

| Aspect | FCA | PCA |
|---|---|---|
| Question answered | Does the software meet its requirements? | Does the documentation match the actual code? |
| Inputs | SRS, test results | SDD, source code, user manuals |
| Timing | Before delivery | Before delivery |
| Focus | Functional correctness | Documentation completeness and accuracy |

---

## Test-Driven Development (TDD)

```
Write failing test → Write minimal code to pass → Refactor → Repeat
     (Red)              (Green)                    (Refactor)
```

**Benefits:** Immediate feedback, high code coverage, design emerges from tests, documentation via tests.
**Limitations:** Steep learning curve, overhead for simple changes, can lead to test-code coupling.

---

## Test Metrics

| Metric | Formula | Purpose |
|---|---|---|
| Defect Density | Defects / KLOC | Quality indicator |
| Defect Detection Efficiency | Defects found in phase / Total defects | Phase effectiveness |
| Test Case Effectiveness | Defects found / Test cases executed | Test efficiency |
| Defect Removal Efficiency (DRE) | Defects removed before delivery / Total defects | Process quality |

$$DRE = \frac{D_{removed}}{D_{removed} + D_{escaped}} \times 100\%$$

A DRE > 95% is considered excellent.
