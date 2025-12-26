# Software Project Management — Tables Summary

Lifecycle Models
- Waterfall: sequential; stable requirements; heavy documentation.
- Iterative: refine through cycles; feedback-driven.
- Incremental: deliver in parts; early value.
- Agile: time-boxed sprints; evolving backlog; customer collaboration.

PERT vs CPM
- PERT: probabilistic durations (o/m/p), TE & variance; uncertainty modeling.
- CPM: deterministic durations; forward/backward pass; slack and critical path.

Dependencies
- FS: successor starts after predecessor finishes; SS: start together; FF: finish together; SF: rare.
- Lead/Lag: offset start/finish timing.

Estimation Methods
- Expert judgment, analogy, Delphi, parametric (COCOMO), FP analysis.
- COCOMO I (PM = a × KLOC^b); COCOMO II (Effort = A × Size^B × ∏ EM; B from SFs).

Risk Responses
- Avoid: change plan to eliminate risk.
- Mitigate: reduce probability/impact.
- Transfer: shift to third party (insurance/vendor).
- Accept: acknowledge; active (contingency) vs passive.

QA vs QC vs Testing
- QA: process-focused, preventive (standards, audits).
- QC: product-focused, detective (inspections).
- Testing: dynamic verification (unit/integration/system/acceptance).

SCM vs Change Management
- SCM: versioning, baselines, branching/tagging, CIs.
- Change: CR intake, impact analysis, CCB approval, traceability.

EVM Key Metrics
- PV (planned), EV (earned), AC (actual).
- CV = EV − AC; SV = EV − PV.
- CPI = EV/AC; SPI = EV/PV.
- EAC (common): BAC/CPI; TCPI: (BAC − EV)/(BAC − AC).

## Advanced Comparison Tables

### COCOMO I vs COCOMO II

| Aspect | COCOMO I (1981) | COCOMO II (2000) |
|--------|------------------|-------------------|
| **Models** | Basic, Intermediate, Detailed | Application Composition, Early Design, Post-Architecture |
| **Size** | KLOC | Object Points, Function Points, KLOC |
| **Modes** | Organic, Semi-detached, Embedded | Replaced by Scale Factors (SF) |
| **Effort** | PM = a×KLOC^b (3 modes) | Effort = A×Size^B×∏EM; B = 0.91+0.01×ΣSF |
| **Cost Drivers** | 15 (Intermediate) | 17 EMs (Product, Platform, Personnel, Project) |
| **Scale Factors** | None | 5 SFs (PREC, FLEX, RESL, TEAM, PMAT) set exponent B |
| **Use Case** | Legacy; simple projects | Modern; captures reuse, COTS, rapid dev |

### Scaled Agile Frameworks Comparison

| Framework | Structure | Coordination | Cadence | Best For |
|-----------|-----------|--------------|---------|----------|
| **SAFe** | Portfolio → Program (ART) → Team | PI Planning every 8-12 weeks | Fixed PIs | Large enterprises; 50-1000+ people; coordination-heavy |
| **LeSS** | Single PO/Backlog → Multiple teams | Overall Retro; shared Sprint Review | Same sprint length | 2-8 teams; minimal overhead; maintain Scrum simplicity |
| **Spotify** | Squads → Tribes; Chapters (roles); Guilds (interests) | Informal; autonomy-driven | Squad-specific | Innovation-focused; autonomous teams; dynamic structure |
| **Nexus** | Integration Team + 3-9 Scrum teams | Nexus Sprint Planning/Review/Retro | Same sprint | 3-9 teams; Scrum extensions; integration focus |

### Git Branching Strategies

| Strategy | Branches | Merging | CI Frequency | Pros | Cons |
|----------|----------|---------|--------------|------|------|
| **Git Flow** | master, develop, feature/*, release/*, hotfix/* | PR to develop; develop→master via release | Moderate (develop) | Clear structure; good for releases | Complex; longer integration cycles |
| **Trunk-based** | main + short feature (<2 days) | Direct to main; feature flags for incomplete | High (daily+) | Fast feedback; simple | Requires discipline; feature flags overhead |
| **GitHub Flow** | main + feature branches | PR to main; deploy from main | High | Simple; deploy-friendly | Less structured for complex releases |

### Deployment Strategies

| Strategy | Mechanism | Rollback | Use Case | Risk |
|----------|-----------|----------|----------|------|
| **Blue-Green** | Two prod environments; switch traffic | Instant (switch back to blue) | Zero-downtime; full validation | Requires 2x infra |
| **Canary** | Gradual rollout (5%→50%→100%) | Auto-rollback on metrics anomaly | Risk mitigation; A/B testing | Monitoring overhead; partial user impact |
| **Rolling** | Sequential update nodes; health checks | Rolling back requires redeployment | K8s/cloud native | Slower than blue-green |
| **Feature Flags** | Deploy disabled; enable per user/environment | Toggle off | Decouple deploy from release; A/B | Flag debt; complexity |

### Motivation Theories Comparison

| Theory | Key Concepts | Application |
|--------|--------------|-------------|
| **Maslow's Hierarchy** | Physiological → Safety → Social → Esteem → Self-Actualization | Address lower needs first; progression |
| **Herzberg Two-Factor** | Hygiene (salary, conditions) prevent dissatisfaction; Motivators (achievement, recognition) drive satisfaction | Don't rely only on hygiene; provide meaningful work |
| **McClelland's Three Needs** | nAch (achievement), nAff (affiliation), nPow (power) | Tailor assignments to individual drivers |
| **Vroom Expectancy** | Motivation = Expectancy × Instrumentality × Valence | Clear effort→performance→reward links; valued rewards |
| **McGregor X/Y** | X (lazy, need control) vs Y (self-motivated, seek responsibility) | Match leadership style; Y fosters empowerment |

### Conflict Resolution Modes (Thomas-Kilmann)

| Mode | Assertiveness | Cooperativeness | Use When | Result |
|------|---------------|-----------------|----------|--------|
| **Competing** | High | Low | Quick decision needed; critical issue | Win-Lose |
| **Collaborating** | High | High | Win-win solution; relationship important | Win-Win (best for lasting) |
| **Compromising** | Medium | Medium | Time pressure; equal power | Lose-Lose (acceptable) |
| **Avoiding** | Low | Low | Issue trivial; cool-off needed | Unresolved (temporary) |
| **Accommodating** | Low | High | Preserve harmony; you're wrong | Lose-Win |

### CMMI Levels at a Glance

| Level | Name | Characteristics | Key Process Areas |
|-------|------|-----------------|-------------------|
| **1** | Initial | Chaotic; success depends on individuals | None (ad-hoc) |
| **2** | Managed | Repeatable processes; project-level discipline | Requirements Mgmt, Project Planning, SCM, QA |
| **3** | Defined | Standard processes across organization | Org Process Focus, Training, Integrated Project Mgmt, Risk Mgmt |
| **4** | Quantitatively Managed | Measured with statistical process control | Quantitative Project Mgmt, Org Process Performance |
| **5** | Optimizing | Continuous improvement; innovation | Causal Analysis, Org Innovation & Deployment |

### Agile Metrics Reference

| Metric | Formula / Meaning | Interpretation | Use Case |
|--------|-------------------|----------------|----------|
| **Velocity** | Avg story points completed per sprint | Stable velocity → predictable capacity | Release planning; capacity forecasting |
| **Burn-down** | Remaining work vs time | Downward trend = on track | Sprint/release progress tracking |
| **Burn-up** | Completed work + total scope vs time | Upward trend; shows scope changes | Scope change visibility |
| **Cumulative Flow** | Work in each state (To Do, In Progress, Done) over time | Width of bands = WIP; horizontal expansion = bottleneck | Kanban flow optimization |
| **Cycle Time** | Time from work start to done | Shorter = faster delivery | Process efficiency |
| **Lead Time** | Time from request to done | Includes wait time | Customer responsiveness |
| **Throughput** | Items completed per time period | Stable throughput = predictable delivery | Capacity planning |
| **Escaped Defects** | Bugs found post-release | Lower = better quality | Quality process effectiveness |

