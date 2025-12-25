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
