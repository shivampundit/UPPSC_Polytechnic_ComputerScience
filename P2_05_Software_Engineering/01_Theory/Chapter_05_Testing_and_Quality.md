# Chapter 05: Testing and Quality

## Objectives
- Explain testing levels, techniques, and support processes.
- Apply QA practices, metrics, and IEEE standards for software quality.

## Theory

### Testing Levels
- Unit (function/class), Integration (interfaces), System (end-to-end), Acceptance (UAT).
- Regression testing and test automation; test plans and cases.

### Testing Techniques
- Black-box: equivalence partitioning, boundary value analysis, decision tables, state-based testing.
- White-box: statement/branch/path coverage; mutation testing.

### Support Processes
- Configuration management (versioning, baselines), change control, release management.
- Defect tracking: severity/priority; triage and resolution workflow.

### Quality Assurance & Metrics
- QA activities: audits, reviews, process adherence, training.
- Metrics: defect density, test coverage, MTBF/MTTR, customer-reported defects, cyclomatic complexity.

### Standards (IEEE/ISO)
- IEEE 829/ISO/IEC/IEEE 29119: test documentation.
- ISO 9001: quality management systems; CMMI maturity levels.

## Key Terms
- Equivalence classes, Boundary values, Coverage, Baseline, CMMI.

## Quick Revision
- Use black-box for inputs; white-box for code paths.
- QA ensures process quality; testing ensures product quality.

## Advanced Topics

### Advanced Testing Techniques
- **Mutation Testing:** Introduce code mutations; verify tests detect them; measure test effectiveness.
- **Fuzz Testing:** Generate random/malformed inputs to find crashes and security vulnerabilities.
- **Property-Based Testing:** Define properties; framework generates test cases (QuickCheck, Hypothesis).
- **Metamorphic Testing:** Test without oracle; verify relationships between inputs/outputs.

### Test Automation and Frameworks
- **Unit Testing:** JUnit, NUnit, pytest, Jest; mock dependencies, test in isolation.
- **Integration Testing:** Test API contracts, database interactions, message queues.
- **End-to-End Testing:** Selenium, Cypress, Playwright; simulate user workflows.
- **Performance Testing:** Load (JMeter, Gatling), stress, spike, endurance tests.

### Shift-Left Testing
- **Early Testing:** Test requirements and design; catch defects early (cheaper to fix).
- **Test-Driven Development (TDD):** Write tests before code; ensures testability.
- **Behavior-Driven Development (BDD):** Gherkin scenarios; business-readable tests.
- **Static Application Security Testing (SAST):** Analyze source code for vulnerabilities.

### Quality Assurance and Process Models
- **CMMI (Capability Maturity Model Integration):** Process maturity levels (Initial, Managed, Defined, Quantitatively Managed, Optimizing).
- **ISO 9001:** Quality management system standards.
- **Six Sigma:** Reduce defects to 3.4 per million; DMAIC (Define, Measure, Analyze, Improve, Control).
- **Test Metrics:** Defect density, test coverage, defect removal efficiency, mean time to detect/fix.
