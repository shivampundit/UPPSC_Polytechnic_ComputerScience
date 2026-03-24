# Chapter 8: Project Monitoring, Earned Value Management, and Closure

## Dimensions of Project Monitoring and Control

Project monitoring tracks actual progress against the plan and takes corrective action when deviations occur.

### What to Monitor

| Dimension | Key Indicators | Method |
|---|---|---|
| **Schedule** | Milestone completion, task progress | Gantt tracking, milestone charts |
| **Cost** | Actual vs. budgeted spending | EVM, budget reports |
| **Scope** | Requirements delivered vs. planned | Traceability matrix |
| **Quality** | Defect rates, test pass rates | Metrics dashboards |
| **Risk** | Risk status, new risks | Risk register reviews |
| **Resources** | Utilization, availability | Resource reports |
| **Technical** | Code quality, architecture compliance | Technical reviews, static analysis |

---

## Earned Value Management (EVM)

EVM integrates scope, schedule, and cost into a single framework that provides objective progress measurement.

### Core EVM Parameters

| Parameter | Abbreviation | Alternative Name | Definition |
|---|---|---|---|
| Planned Value | PV | **BCWS** (Budgeted Cost of Work Scheduled) | Budgeted cost of work that should have been done by now |
| Earned Value | EV | **BCWP** (Budgeted Cost of Work Performed) | Budgeted cost of work actually completed |
| Actual Cost | AC | **ACWP** (Actual Cost of Work Performed) | Actual cost incurred for work completed |
| Budget at Completion | BAC | — | Total budget for the project |

### EVM Indicators

| Indicator | Formula | Interpretation |
|---|---|---|
| **Cost Variance (CV)** | $CV = EV - AC$ | CV > 0: under budget; CV < 0: over budget |
| **Schedule Variance (SV)** | $SV = EV - PV$ | SV > 0: ahead; SV < 0: behind schedule |
| **Cost Performance Index (CPI)** | $CPI = \frac{EV}{AC}$ | CPI > 1: under budget; CPI < 1: over budget |
| **Schedule Performance Index (SPI)** | $SPI = \frac{EV}{PV}$ | SPI > 1: ahead; SPI < 1: behind schedule |

### Interpretation Summary

| CPI | SPI | Situation |
|---|---|---|
| > 1 | > 1 | Under budget AND ahead of schedule (ideal) |
| > 1 | < 1 | Under budget BUT behind schedule |
| < 1 | > 1 | Over budget BUT ahead of schedule |
| < 1 | < 1 | Over budget AND behind schedule (worst) |

### Forecasting with EVM

| Forecast | Formula | Meaning |
|---|---|---|
| **Estimate at Completion (EAC)** — typical | $EAC = \frac{BAC}{CPI}$ | If current cost trends continue |
| **EAC** — atypical variance | $EAC = AC + (BAC - EV)$ | If past variance was one-time |
| **EAC** — both factors | $EAC = AC + \frac{BAC - EV}{CPI \times SPI}$ | If both cost and schedule trends continue |
| **Estimate to Complete (ETC)** | $ETC = EAC - AC$ | Remaining cost |
| **Variance at Completion (VAC)** | $VAC = BAC - EAC$ | Expected over/under at end |
| **To-Complete Performance Index (TCPI)** | $TCPI = \frac{BAC - EV}{BAC - AC}$ | Required future CPI to finish on budget |

---

### EVM Worked Example

**Project:** Budget = $100,000 (BAC), Duration = 10 months

**At Month 6:**
- Planned: 60% complete → PV = $60,000
- Actual work completed: 50% → EV = $50,000
- Actual cost spent: $65,000 → AC = $65,000

| Indicator | Calculation | Result | Interpretation |
|---|---|---|---|
| CV | 50,000 - 65,000 | **-$15,000** | $15K over budget |
| SV | 50,000 - 60,000 | **-$10,000** | $10K worth of work behind schedule |
| CPI | 50,000 / 65,000 | **0.77** | Getting only $0.77 value per $1 spent |
| SPI | 50,000 / 60,000 | **0.83** | Only 83% of planned progress |
| EAC | 100,000 / 0.77 | **$129,870** | Project will cost ~$130K at current rate |
| ETC | 129,870 - 65,000 | **$64,870** | Still need ~$65K to finish |
| VAC | 100,000 - 129,870 | **-$29,870** | Will be ~$30K over budget |
| TCPI | (100K-50K)/(100K-65K) | **1.43** | Need CPI of 1.43 to finish on budget (very difficult) |

### EVM Graph

```
$ (thousands)
│
80├                           ╱ AC (actual cost - rising steeply)
   │                        ╱
70├                      ╱
   │                   ╱
65├─────────────────╳─── AC = $65K at month 6
   │               ╱  
60├─────────────╳──── PV = $60K planned at month 6
   │           ╱ │
50├────────╳──── EV = $50K earned at month 6
   │      ╱  │ ↕ CV = -$15K
   │     ╱   ↕ SV = -$10K
40├───╱───
   │  ╱
30├╱
   │
   └──┬──┬──┬──┬──┬──┬──┬──┬──┬──►
      1  2  3  4  5  6  7  8  9  10  Month
```

---

## Error Tracking

### Defect Tracking Process

```
Report → Classify → Assign → Investigate → Fix → Verify → Close
   │                                                   ↗
   └── Duplicate/Invalid ──→ Reject ──→ Close
```

### Defect Tracking Metrics

| Metric | Description |
|---|---|
| Open defects over time | Trend shows if defects are being resolved faster than found |
| Defect arrival rate | New defects per time period |
| Defect closure rate | Resolved defects per time period |
| Average time to resolution | Speed of fixing |
| Defect by severity | Distribution of critical/major/minor/cosmetic |
| Defect by module | Which modules are most defect-prone |

### Defect Convergence Chart

```
Defects
│
│     ╱ Found (cumulative)
│    ╱
│   ╱  ╌╌╌╌╌╌╌╌╌╌╌╌  ← converging
│  ╱ ╌╌╌
│ ╱╌╌  Fixed (cumulative)
│╱╌
│
└───────────────────────────► Time
   When curves converge → system stabilizing → ready for release
```

---

## Project Closure

### Closure Activities

| Activity | Description |
|---|---|
| Final delivery | Hand over all deliverables to customer |
| Acceptance sign-off | Customer formally accepts the product |
| Financial closure | Close accounts, settle contracts, final invoicing |
| Release resources | Return team members, equipment, facilities |
| Archive artifacts | Archive all project documents, code, and data |
| Post-project review | Lessons learned session |
| Update organizational process assets | Record metrics, templates, and lessons learned |

### Lessons Learned

| Category | Questions to Address |
|---|---|
| What went well | Which practices should be repeated? |
| What went wrong | What caused problems? How can they be prevented? |
| Process | Were processes adequate? What needs improvement? |
| Tools | Were tools effective? What's needed? |
| Estimates | How accurate were estimates? What adjustment factors? |
| Risks | Which risks materialized? Were responses adequate? |
| Team | What worked in team dynamics? What didn't? |

### Project Closure Report

```
1. Project Summary
   - Objectives (planned vs. achieved)
   - Scope (planned vs. delivered)
2. Schedule Performance
   - Planned vs. actual timeline
   - Milestone completion dates
3. Cost Performance
   - Budget vs. actual cost
   - EVM summary (final CPI, SPI)
4. Quality Summary
   - Defect metrics
   - Customer satisfaction
5. Risk Summary
   - Risks that materialized
   - Effectiveness of responses
6. Lessons Learned
   - Key insights for future projects
7. Outstanding Items
   - Open issues transferred to maintenance
   - Known defects deferred to future releases
8. Sign-off
   - Customer acceptance
   - Management approval
```

---

## Project Management Maturity

### OPM3 (Organizational Project Management Maturity Model)

| Level | Description |
|---|---|
| Standardize | Common processes defined and documented |
| Measure | Processes measured with key performance indicators |
| Control | Processes controlled — deviations detected and corrected |
| Continuously Improve | Processes improved based on quantitative feedback |

Applied across three domains: Project Management, Program Management, Portfolio Management.
