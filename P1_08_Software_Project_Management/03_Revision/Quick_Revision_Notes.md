# Software Project Management — Quick Revision Notes

- Lifecycle Models: Waterfall (stable requirements), Iterative/Incremental, Spiral (risk-driven), Agile (Scrum/Kanban). Phases: Initiation → Planning → Execution → Monitoring & Control → Closure.
- Governance: Stage gates, baselines (scope/schedule/cost), change control; frameworks: PMBOK knowledge areas; PRINCE2 product-based planning; quality systems (ISO/CMMI).
- Estimation: LOC vs Function Points (ILF/EIF/EI/EO/EQ + GSC/TDI); expert judgment, analogy, Delphi; COCOMO I (modes: Organic/Semi-detached/Embedded); COCOMO II (Effort = A × Size^B × ∏ EM; B from SFs); Putnam/Rayleigh staffing.
- Scheduling: WBS → activities; dependencies (FS/SS/FF/SF) with leads/lags; Gantt; PERT (TE = (o+4m+p)/6; variance = ((p−o)/6)^2); CPM (critical path, slack/float); crashing; resource leveling.
- Risk Management: Identify (brainstorm, checklists), qualitative (prob/impact matrix), quantitative (EMV, decision trees, Monte Carlo), responses (avoid/mitigate/transfer/accept); risk register fields and triggers.
- Quality & Metrics: QA (preventive, process) vs QC (detective, product); reviews/inspections; metrics (defect density, DRE, complexity, coverage); reliability (MTBF/MTTF/MTTR); traceability matrices.
- SCM & Change: Configuration items; versioning (branching/tagging); baselines; change requests, impact analysis, CCB approvals; release mgmt; DevOps tooling (Git, CI/CD, artifacts, feature flags, IaC).
- Team & Communication: Org structures (functional/projectized/matrix); motivation (Maslow/Herzberg/McClelland); leadership (servant leadership); stakeholder analysis; communication plan; information radiators; conflict resolution; BATNA; remote best practices.
- Monitoring & EVM: PV/EV/AC; CV = EV−AC; SV = EV−PV; CPI = EV/AC; SPI = EV/PV; forecasts (EAC, ETC, TCPI); reports and corrective actions; closure (acceptance, handover, lessons learned, procurement closure).

High-Yield Nuggets
- Critical Path: zero slack → project duration; crashing trades time for cost.
- COCOMO II: scale factors set exponent B; EMs multiply effort.
- DRE: removed / (removed + escaped); aim high pre-release.
- CPI/SPI: <1 is poor performance; use to guide corrections.

## Advanced Concepts

### Scaled Agile & Frameworks
- **SAFe (Scaled Agile Framework)**: Portfolio/Program/Team levels; PI (Program Increment) planning every 8-12 weeks; ARTs (Agile Release Trains) align multiple teams.
- **LeSS (Large-Scale Scrum)**: Single PO, single Product Backlog, multiple teams (2-8); minimizes scaling overhead.
- **Spotify Model**: Squads (cross-functional teams), Tribes (group of squads), Chapters (similar roles), Guilds (interest communities).

### Advanced Estimation
- **Cone of Uncertainty**: ±4x at concept → ±1.25x at detailed design; estimates refine with knowledge.
- **Monte Carlo**: simulates thousands of project iterations; outputs cumulative probability curves for cost/schedule.
- **Three-point PERT**: Optimistic + 4×Most Likely + Pessimistic / 6; Standard Deviation = (P−O)/6.
- **Story Points & Velocity**: relative sizing (Fibonacci); team velocity = avg points/sprint; forecast releases.

### Risk Deep Dive
- **Sensitivity Analysis (Tornado)**: ranks variables by impact; wider bars = higher influence on outcome.
- **EMV & Decision Trees**: EMV = Σ(Probability × Impact); decision nodes (squares), chance nodes (circles).
- **Risk-adjusted Backlog**: prioritize high-risk stories early for learning; spikes for technical unknowns.
- **Contingency vs Management Reserve**: contingency for known risks; management reserve for unknown-unknowns.

### Quality Standards
- **CMMI Levels**: 1-Initial (chaotic), 2-Managed (repeatable), 3-Defined (standardized), 4-Quantitatively Managed (measured), 5-Optimizing (continuously improving).
- **Six Sigma DMAIC**: Define, Measure, Analyze, Improve, Control; target <3.4 DPMO.
- **TDD (Test-Driven Development)**: Red (failing test) → Green (pass) → Refactor; ensures testability.

### SCM & DevOps
- **Git Flow**: master (prod), develop (integration), feature/release/hotfix branches; structured but heavy.
- **Trunk-based Dev**: short-lived branches (<2 days); continuous integration; feature flags for incomplete work.
- **Blue-Green Deployment**: 2 prod environments; switch traffic after validation; instant rollback.
- **Canary Release**: gradual rollout (5%→50%→100%); monitor metrics; auto-rollback on anomalies.
- **IaC (Infrastructure as Code)**: Terraform, Ansible; version-controlled infra; immutable infrastructure.

### Team Dynamics
- **Tuckman's Stages**: Forming→Storming→Norming→Performing→Adjourning; PM facilitates through conflict.
- **Motivation Theories**: Maslow (hierarchy of needs), Herzberg (hygiene factors vs motivators), McClelland (nAch/nAff/nPow), Vroom (Expectancy × Instrumentality × Valence).
- **Conflict Modes (Thomas-Kilmann)**: Competing, Collaborating (win-win), Compromising, Avoiding, Accommodating.
- **Psychological Safety**: team climate for risk-taking and admitting mistakes; fosters innovation.

### EVM Forecasting
- **EAC variations**: BAC/CPI (typical variance), AC+(BAC−EV) (atypical), AC+(BAC−EV)/(CPI×SPI) (both factors).
- **TCPI (To-Complete Performance Index)**: (BAC−EV)/(BAC−AC) to meet BAC; (BAC−EV)/(EAC−AC) to meet EAC; >1 = need better efficiency.
- **VAC (Variance At Completion)**: BAC − EAC; negative = projected over budget.

### Agile Metrics
- **Burn-down/Burn-up**: burn-down shows remaining work; burn-up shows completed work + scope changes.
- **Cumulative Flow Diagram (CFD)**: visualizes work distribution across states; width = WIP; identifies bottlenecks.
- **Cycle Time vs Lead Time**: Cycle = work start→done; Lead = request→done; shorter = faster delivery.
- **Velocity Stability**: consistent velocity over sprints → predictable capacity; use for release planning.

## Common Pitfalls & Troubleshooting
- **Pitfall**: Ignoring critical path slack → delays cascade. **Solution**: Monitor critical activities closely; buffer management.
- **Pitfall**: CPI/SPI >1 misinterpreted as good if scope cut. **Solution**: Validate EV against delivered value, not just plan.
- **Pitfall**: Over-optimistic estimates. **Solution**: Use three-point PERT; apply cone of uncertainty; retrospective calibration.
- **Pitfall**: Risk register becomes static. **Solution**: Active triggers; periodic reviews; risk burn-down chart.
- **Pitfall**: Quality metrics gamed (e.g., 100% coverage with weak tests). **Solution**: Combine metrics (mutation testing); qualitative reviews.
- **Pitfall**: Branching chaos in SCM. **Solution**: Adopt clear strategy (Git Flow/Trunk-based); automate CI/CD gates.
- **Pitfall**: Communication overload. **Solution**: Right-size meetings; async docs; targeted stakeholder plans.

