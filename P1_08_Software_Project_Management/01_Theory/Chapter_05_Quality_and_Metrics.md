# Chapter 05: Quality & Metrics

## Objectives
- Understand quality assurance vs quality control
- Apply software metrics for process and product quality
- Use standards and reviews/audits to improve outcomes

## Theory
### Quality Concepts
- QA: process-focused; preventive activities
- QC: product-focused; inspection and testing
- Standards: ISO 9001, CMMI levels, IEEE standards

### Reviews & Audits
- Technical reviews, walkthroughs, inspections (Fagan)
- Audits for compliance; corrective/preventive actions

### Metrics
- Process: effort variance, schedule variance, defect arrival rate
- Product: defect density, DRE, cyclomatic complexity, code coverage
- Reliability: MTBF, MTTF, MTTR

### Testing Strategy
- Unit, integration, system, acceptance; test planning; traceability

## Key Terms
- QA/QC, Inspection, Audit
- Defect density, DRE, Complexity
- MTBF, MTTF, MTTR

## Quick Revision
- QA prevents; QC detects
- Reviews catch defects early; audits ensure compliance
- Metrics must be actionable and interpreted carefully

## Advanced Topics

### Quality Models & Standards
- **ISO 9001**: Quality management system; Plan-Do-Check-Act (PDCA) cycle; continual improvement
- **CMMI (Capability Maturity Model Integration)**: Process maturity levels 1-5 (Initial → Optimizing); process areas (e.g., Requirements Management, Configuration Management)
- **Six Sigma**: DMAIC (Define, Measure, Analyze, Improve, Control); reduce defects to < 3.4 per million
- **TQM (Total Quality Management)**: customer focus, continuous improvement, employee involvement

### Inspection & Review Techniques
- **Fagan Inspection**: formal; roles (moderator, author, inspectors); planning → overview → preparation → meeting → rework → follow-up
- **Walkthrough**: informal; author-led; peers provide feedback
- **Peer review**: lightweight; async or sync; focus on learning and defect detection
- **Checklist-based reviews**: standardized criteria; ensures coverage

### Software Metrics Deep Dive
- **Complexity metrics**: Cyclomatic complexity (McCabe) = E − N + 2P; Halstead metrics (operators/operands)
- **Size metrics**: LOC, Function Points, Object Points
- **Defect metrics**: Defect density (defects/KLOC), DRE (Defect Removal Efficiency) = defects_pre / (defects_pre + defects_post)
- **Test coverage**: Statement, branch, path, condition coverage; mutation testing
- **Maintainability Index**: combines complexity, LOC, comment density; 0-100 scale
- **Technical debt**: metaphor for shortcuts; measured via code smells, duplications, rule violations (SonarQube)

### Reliability & Availability
- **MTBF (Mean Time Between Failures)**: average uptime between failures
- **MTTF (Mean Time To Failure)**: for non-repairable systems
- **MTTR (Mean Time To Repair)**: average downtime for fix
- **Availability** = MTBF / (MTBF + MTTR)
- **Failure rate λ**: failures per unit time; Reliability R(t) = e^(-λt)

### Test Strategy & Automation
- **Test pyramid**: Unit (base; fast, many) → Integration → E2E (top; slow, few)
- **Shift-left testing**: early testing; TDD, BDD; static analysis
- **CI/CD testing**: automated unit/integration tests on every commit; smoke/sanity tests for deployment
- **Exploratory testing**: unscripted; learning-driven; complements scripted tests
- **Performance/Load/Stress testing**: JMeter, Gatling; SLAs for response time/throughput

### Quality Gates & Definition of Done
- **Quality gate**: criteria for phase exit (code coverage > 80%, no critical bugs, security scan passed)
- **Definition of Done (DoD)**: checklist for user story completion (code reviewed, tests passed, docs updated, deployed to staging)
