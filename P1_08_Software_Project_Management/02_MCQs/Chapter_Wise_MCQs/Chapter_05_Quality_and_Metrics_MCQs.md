# Chapter 05: Quality & Metrics — MCQs

1) QA vs QC difference:
- A. QA detects defects; QC prevents defects
- B. QA prevents defects (process-focused); QC detects defects (product-focused)
- C. Both are testing
- D. QC is management only
- Answer: B — QA is preventive; QC inspects outputs.

2) An inspection (Fagan) is:
- A. A dynamic test only
- B. A structured peer review of artifacts to find defects early
- C. A budget review
- D. A performance test
- Answer: B — Formal defect detection process.

3) Defect density typically measures:
- A. Defects per KLOC or per FP
- B. Defects per sprint only
- C. Defects per developer
- D. Bugs per test case
- Answer: A — Normalize by size to compare quality.

4) DRE (defect removal efficiency) equals:
- A. Removed defects / (removed + escaped defects)
- B. Escaped / removed
- C. Removed × escaped
- D. Bugs / time
- Answer: A — Fraction of total defects caught before release.

5) Cyclomatic complexity (McCabe) formula:
- A. M = E − N + 2P
- B. M = nodes × edges
- C. M = tests − bugs
- D. M = LOC/FP
- Answer: A — Graph-based measure of paths.

6) Code coverage types include:
- A. Statement, branch/decision, condition, path
- B. Budget, schedule, risk
- C. LOC, FP, KLOC
- D. PV, EV, AC
- Answer: A — Different granularities of coverage.

7) Reliability metrics include:
- A. MTBF, MTTF, MTTR
- B. CPI, SPI
- C. DRE, LOC
- D. WBS, AON
- Answer: A — Mean time measures for reliability/repair.

8) Standards/frameworks for quality:
- A. ISO 9001, CMMI, IEEE standards
- B. AON/PERT
- C. COCOMO
- D. BATNA
- Answer: A — Widely used quality/process standards.

9) A traceability matrix maps:
- A. Requirements ↔ tests ↔ design ↔ code
- B. Budget ↔ schedule
- C. Risks ↔ vendors
- D. CI ↔ CD
- Answer: A — Ensures coverage and alignment.

10) Good metrics are:
- A. Arbitrary and unactionable
- B. Few, meaningful, and drive decisions without perverse incentives
- C. Hidden from teams
- D. Only vanity metrics
- Answer: B — Use actionable, balanced indicators.

**Q11.** ISO 9001 emphasizes:
- A. No documentation
- B. Quality management system with PDCA (Plan-Do-Check-Act) cycle
- C. Only testing
- D. No customer focus
- **Correct Answer:** B  
- **Explanation:** ISO 9001 provides framework for continual improvement and customer satisfaction.

**Q12.** CMMI maturity levels are:
- A. 1-3 only
- B. 1 (Initial), 2 (Managed), 3 (Defined), 4 (Quantitatively Managed), 5 (Optimizing)
- C. Only level 5
- D. No levels
- **Correct Answer:** B  
- **Explanation:** Capability Maturity Model Integration assesses process maturity.

**Q13.** Six Sigma aims for:
- A. High defect rates
- B. < 3.4 defects per million opportunities (DPMO)
- C. No metrics
- D. Only cost reduction
- **Correct Answer:** B  
- **Explanation:** Six Sigma targets near-zero defects through DMAIC methodology.

**Q14.** Halstead metrics measure:
- A. Only LOC
- B. Operators and operands in code; complexity and volume
- C. Only test cases
- D. Only defects
- **Correct Answer:** B  
- **Explanation:** Software science metrics based on operators/operands count.

**Q15.** Mutation testing:
- A. Tests only performance
- B. Introduces code mutations (faults) to assess test suite effectiveness
- C. Only stress testing
- D. No testing
- **Correct Answer:** B  
- **Explanation:** Validates whether tests detect injected defects; measures test quality.

**Q16.** Technical debt refers to:
- A. Financial loans
- B. Shortcuts/poor design choices requiring future rework
- C. Only documentation gaps
- D. Hardware costs
- **Correct Answer:** B  
- **Explanation:** Metaphor for accumulated quality compromises; interest = maintenance cost.

**Q17.** TDD (Test-Driven Development) workflow is:
- A. Code first, test later
- B. Write failing test → write code to pass → refactor
- C. No tests
- D. Only manual testing
- **Correct Answer:** B  
- **Explanation:** Red-Green-Refactor cycle ensures testability and coverage.

**Q18.** Definition of Done (DoD) ensures:
- A. Work is complete per agreed criteria (coded, tested, reviewed, docs updated)
- B. Only coding done
- C. No testing needed
- D. Only deployment
- **Correct Answer:** A  
- **Explanation:** Shared checklist for user story/task completion.

**Q19.** SonarQube provides:
- A. Only version control
- B. Static code analysis for bugs, vulnerabilities, code smells, coverage
- C. Only manual reviews
- D. No quality metrics
- **Correct Answer:** B  
- **Explanation:** Continuous inspection platform for code quality and security.

**Q20.** Quality gate in CI/CD pipeline:
- A. No criteria
- B. Automated checks (coverage %, critical bugs, security scan) before promotion
- C. Only manual approval
- D. Eliminates testing
- **Correct Answer:** B  
- **Explanation:** Enforces quality standards; fails build if criteria not met.
