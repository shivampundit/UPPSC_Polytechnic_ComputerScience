# Software Project Management — At a Glance

- Lifecycle: I → P → E → M&C → C; choose Waterfall for stable requirements; Agile for change-friendly contexts.
- Baselines: fix scope/schedule/cost; use stage gates for governance.
- Estimation: FP vs LOC; COCOMO II Effort = A × Size^B × ∏ EM; scale factors set B; Delphi reduces bias.
- Scheduling: PERT TE = (o+4m+p)/6; variance = ((p−o)/6)^2; CPM finds critical path (zero slack); crash selectively.
- Risks: register with owners/triggers; responses = avoid/mitigate/transfer/accept; use prob–impact matrix.
- Quality: QA (prevent), QC (detect); inspections early; metrics (defect density, DRE, complexity, coverage); reliability MTBF/MTTR.
- SCM/Change: CIs, branching/tagging, baselines; CR → impact → CCB → implement; traceability end-to-end; release mgmt.
- Team/Comms: matrix org, Herzberg, servant leadership; stakeholder comms plan; radiators (burndown/Kanban); conflict strategies; BATNA.
- EVM: PV/EV/AC; CV = EV−AC; SV = EV−PV; CPI = EV/AC; SPI = EV/PV; EAC ≈ BAC/CPI; act on variances.

Exam Nuggets
- Critical path drives duration; crashing raises cost.
- CPI/SPI < 1 → underperforming; plan corrective actions.
- Transfer risk via insurance/vendor; mitigate by design/testing.

## Advanced Summary

| Topic | Key Formulas / Concepts | Pro Tips |
|-------|-------------------------|----------|
| **Estimation** | COCOMO II: Effort = A×Size^B×∏EM; B from 5 SFs; 17 EMs. Three-point: (O+4M+P)/6; σ=(P−O)/6 | Cone of uncertainty: ±4x → ±1.25x; Monte Carlo for probability curves; story points + velocity for Agile |
| **Scheduling** | PERT: TE=(o+4m+p)/6; σ²=((p−o)/6)²; σ_path=√(Σσ²). CPM: ES/EF (forward), LS/LF (backward); slack=LS−ES | Critical Chain adds buffers; Monte Carlo schedule simulation; fast-track increases risk |
| **Risk** | EMV = Σ(P×I); Decision trees; Tornado for sensitivity; Risk exposure = P×I | Risk-adjusted backlog; contingency (known) vs management reserve (unknown-unknown); triggers for proactive response |
| **Quality** | DRE = removed/(removed+escaped); Defect Density = defects/KLOC; M (McCabe) = E−N+2P | TDD: Red→Green→Refactor; CMMI levels 1-5; Six Sigma <3.4 DPMO; DoD checklist; SonarQube gates |
| **SCM** | Git Flow: master/develop/feature/release/hotfix; Trunk-based: <2 day branches + feature flags | Blue-green deployment (zero-downtime); Canary (5%→100%); IaC (Terraform/Ansible); SemVer MAJOR.MINOR.PATCH |
| **EVM** | CV=EV−AC; SV=EV−PV; CPI=EV/AC; SPI=EV/PV; EAC≈BAC/CPI; TCPI=(BAC−EV)/(BAC−AC) | CPI/SPI <1 = trouble; TCPI>1 = need better future efficiency; VAC=BAC−EAC (negative = over budget) |
| **Team** | Tuckman: Forming→Storming→Norming→Performing. Channels = N(N−1)/2. Conflict: Collaborate (win-win) | Herzberg: hygiene (salary) vs motivators (achievement); Psychological safety enables innovation; Situational leadership |
| **Agile Metrics** | Velocity = avg story points/sprint; Burn-down (remaining); Burn-up (completed+scope); CFD (WIP) | Cycle time (start→done); Lead time (request→done); Throughput (items/period); Stability → predictability |

### Scaled Agile at a Glance
- **SAFe**: Portfolio/Program/Team levels; PI planning every 8-12 weeks; ARTs sync multiple teams.
- **LeSS**: Single PO/Backlog for 2-8 teams; minimalist scaling.
- **Spotify**: Squads (teams), Tribes (missions), Chapters (roles), Guilds (interests).

### DevOps Pipeline Stages
1. Commit → 2. Build → 3. Unit Test → 4. Integration Test → 5. Static Analysis → 6. Security Scan → 7. Package → 8. Deploy Staging → 9. Smoke Test → 10. Deploy Production (Blue-Green/Canary).

### Critical Formulas Quick Reference
```
PERT: TE = (o+4m+p)/6; σ = (p−o)/6; Path σ = √(Σσ²)
COCOMO: Effort = A × Size^B × ∏EM_i; B = f(PREC, FLEX, RESL, TEAM, PMAT)
EVM: CV=EV−AC; SV=EV−PV; CPI=EV/AC; SPI=EV/PV
     EAC=BAC/CPI; ETC=EAC−AC; VAC=BAC−EAC; TCPI=(BAC−EV)/(BAC−AC)
DRE = Removed / (Removed + Escaped)
Defect Density = Defects / KLOC
Cyclomatic Complexity: M = E − N + 2P
Channels = N(N−1)/2
```

