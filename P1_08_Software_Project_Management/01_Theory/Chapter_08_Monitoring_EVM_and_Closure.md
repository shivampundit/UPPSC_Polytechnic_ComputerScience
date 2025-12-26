# Chapter 08: Monitoring, EVM & Closure

## Objectives
- Monitor project performance using Earned Value Management (EVM)
- Report status, manage variances, and take corrective actions
- Plan project closure and lessons learned

## Theory
### Monitoring & Control
- Baselines: scope, schedule, cost; change control maintains integrity
- KPIs: milestone completion, defect rates, velocity, burnup/burndown

### Earned Value Management (EVM)
- Planned Value (PV), Earned Value (EV), Actual Cost (AC)
- Cost Variance (CV = EV − AC), Schedule Variance (SV = EV − PV)
- CPI = EV/AC, SPI = EV/PV; forecast: EAC, ETC, TCPI
- Interpretation: CPI < 1 over budget; SPI < 1 behind schedule

### Reporting & Actions
- Status reports, dashboards, variance analysis, corrective/preventive actions
- Risk/issue logs; change requests; management reviews

### Closure
- Acceptance, handover, documentation, final reports
- Post-mortem/retrospective; lessons learned; archive artifacts
- Contract closure: fixed-price, T&M, milestones; procurement records

## Key Terms
- PV, EV, AC, CV, SV, CPI, SPI
- EAC, ETC, TCPI, Variance analysis
- Closure, Retrospective, Procurement

## Quick Revision
- EVM provides objective performance measures
- CPI/SPI guide corrective actions and forecasts
- Closure consolidates knowledge and formalizes completion

## Advanced Topics

### EVM Formulas & Forecasting
- **Basic**: PV (Planned Value), EV (Earned Value), AC (Actual Cost)
- **Variances**: CV = EV − AC (cost variance); SV = EV − PV (schedule variance)
- **Indices**: CPI = EV/AC (cost performance); SPI = EV/PV (schedule performance)
- **Forecasts**:
  - EAC (Estimate At Completion): BAC/CPI (assumes current performance continues); AC + (BAC − EV) (atypical variance); AC + [(BAC − EV)/(CPI × SPI)] (both factors)
  - ETC (Estimate To Complete) = EAC − AC
  - VAC (Variance At Completion) = BAC − EAC
  - TCPI (To-Complete Performance Index): (BAC − EV)/(BAC − AC) or (BAC − EV)/(EAC − AC)
- **Interpretation**: CPI/SPI > 1 ahead; < 1 behind; = 1 on target

### Performance Baselines
- **Scope baseline**: WBS + WBS dictionary + scope statement
- **Schedule baseline**: approved project schedule with start/finish dates
- **Cost baseline**: time-phased budget (S-curve); used for EV measurement
- **Change control**: Integrated Change Control Process; CCB approves baseline changes

### Agile Metrics
- **Velocity**: story points completed per sprint; trend over time; capacity planning
- **Burn-down**: remaining work vs time; sprint burn-down, release burn-down
- **Burn-up**: completed work vs total scope; tracks scope changes
- **Cumulative Flow Diagram (CFD)**: work in each state over time; identifies bottlenecks
- **Cycle time & Lead time**: Cycle = start work → done; Lead = request → done
- **Throughput**: items completed per time period; stability indicates predictability
- **Escaped defects**: bugs found post-release; quality metric

### Dashboards & Reporting
- **Executive dashboard**: high-level KPIs (RAG status, CPI/SPI, top risks); trend arrows
- **Team dashboard**: detailed metrics (velocity, burn-down, defect counts, build status)
- **Stakeholder-specific**: tailor frequency, detail, and medium to audience needs
- **Automated reporting**: extract from tools (Jira, Git, CI/CD); reduce manual overhead

### Closure Activities
- **Deliverable acceptance**: formal sign-off from customer/sponsor; acceptance criteria validated
- **Administrative closure**: archive documents, update knowledge bases, release resources
- **Financial closure**: final invoices, cost reconciliation, close purchase orders
- **Contract closure**: vendor performance evaluation, warranty terms, lessons for future procurements
- **Post-mortem / Retrospective**: what went well, what didn't, action items for next project
- **Lessons learned database**: capture wins, pitfalls, estimations accuracy, risks materialized; organizational process assets

### Procurement Closure
- **Contract types recap**: Fixed-price (FP; vendor risk), Cost-reimbursable (CR; buyer risk), Time & Materials (T&M; hybrid)
- **Performance reviews**: SLA compliance, quality, responsiveness
- **Close-out report**: deliverables received, payments made, disputes resolved
- **Warranty/support period**: transition to operations; handover documentation
