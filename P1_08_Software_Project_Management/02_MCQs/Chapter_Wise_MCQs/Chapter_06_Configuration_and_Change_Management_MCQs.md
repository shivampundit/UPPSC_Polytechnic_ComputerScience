# Chapter 06: Configuration & Change Management — MCQs

1) A configuration item (CI) is:
- A. Only source code
- B. Any managed artifact (code, docs, tests, configs) under SCM
- C. Only binaries
- D. Only requirements
- Answer: B — Items tracked for versioning and control.

2) A baseline is:
- A. Latest commit always
- B. An approved snapshot for reference/control
- C. A rollback point only
- D. A branch name
- Answer: B — Fixed reference for audits and variance.

3) Branching strategies include:
- A. Git-flow, trunk-based development
- B. Waterfall only
- C. AON
- D. FP
- Answer: A — Common approaches for parallel work.

4) A Change Control Board (CCB) is responsible for:
- A. Estimation only
- B. Reviewing/approving change requests after impact analysis
- C. Coding features
- D. Testing only
- Answer: B — Governance of changes.

5) Impact analysis considers:
- A. Scope, cost, schedule, risk, quality implications
- B. Only LOC
- C. Only sprint capacity
- D. Only vendor costs
- Answer: A — Full lifecycle impact.

6) Traceability ensures:
- A. No testing is needed
- B. Links from requirements → code → tests → releases
- C. Only budgeting
- D. Only HR planning
- Answer: B — Visibility across artifacts.

7) Release management includes:
- A. Packaging, deployment, rollback, environment management
- B. Only coding
- C. EVM calculations
- D. PERT charts
- Answer: A — Operationalizing delivery.

8) Feature flags are used to:
- A. Replace version control
- B. Toggle functionality at runtime for safe rollout
- C. Eliminate testing
- D. Avoid baselines
- Answer: B — Control exposure and enable canary.

9) CI/CD pipelines automate:
- A. Builds, tests, deployments with gates
- B. Only scheduling
- C. Only risk registers
- D. Only budgets
- Answer: A — Continuous integration/delivery.

10) Tagging in SCM is for:
- A. Marking specific commits/releases for reference
- B. Removing history
- C. Creating branches only
- D. Renaming files
- Answer: A — Immutable labels on history.

**Q11.** Git Flow branching model uses:
- A. Only master branch
- B. master, develop, feature/*, release/*, hotfix/*
- C. No branches
- D. Only feature branches
- **Correct Answer:** B  
- **Explanation:** Structured branching with production (master), integration (develop), and supporting branches.

**Q12.** Trunk-based development emphasizes:
- A. Long-lived feature branches
- B. Short-lived branches merged to trunk/main frequently (daily)
- C. No version control
- D. No integration
- **Correct Answer:** B  
- **Explanation:** Continuous integration with minimal branches; uses feature flags for incomplete work.

**Q13.** Blue-green deployment enables:
- A. No rollback
- B. Zero-downtime deployment by switching traffic between two environments
- C. Only testing
- D. No automation
- **Correct Answer:** B  
- **Explanation:** Blue (current) and green (new) environments; rollback = switch back to blue.

**Q14.** Canary release involves:
- A. Full deployment immediately
- B. Gradual rollout to subset of users; monitor metrics; expand or rollback
- C. No monitoring
- D. No testing
- **Correct Answer:** B  
- **Explanation:** Risk mitigation by phased exposure (5% → 50% → 100%).

**Q15.** Feature toggle (flag) benefits include:
- A. Replacing version control
- B. Decouple deployment from release; A/B testing; safe rollback
- C. Eliminate testing
- D. No configuration
- **Correct Answer:** B  
- **Explanation:** Enable/disable features at runtime without code changes.

**Q16.** Infrastructure as Code (IaC) tools include:
- A. Only manual scripts
- B. Terraform, Ansible, CloudFormation, Chef, Puppet
- C. No automation
- D. Only documentation
- **Correct Answer:** B  
- **Explanation:** Declarative/imperative infrastructure provisioning via code.

**Q17.** Configuration audit verifies:
- A. Only budgets
- B. CI content matches documentation; reproducible builds
- C. Only schedules
- D. No verification
- **Correct Answer:** B  
- **Explanation:** Physical audit ensures consistency between baseline and actual artifacts.

**Q18.** Change advisory board (CAB) typically reviews:
- A. Only code
- B. Change requests with impact analysis, risk, and scheduling
- C. Only tests
- D. No changes
- **Correct Answer:** B  
- **Explanation:** ITIL governance body for change approval.

**Q19.** Semantic versioning (SemVer) format is:
- A. Random numbers
- B. MAJOR.MINOR.PATCH (breaking.feature.bugfix)
- C. Only dates
- D. No version
- **Correct Answer:** B  
- **Explanation:** 1.4.2 = major version 1, 4 minor updates, 2 patches; breaking change increments major.

**Q20.** Artifact repository (Nexus/Artifactory) stores:
- A. Only source code
- B. Built binaries, libraries, Docker images with versioning
- C. Only documents
- D. No artifacts
- **Correct Answer:** B  
- **Explanation:** Centralized storage for immutable build outputs.
