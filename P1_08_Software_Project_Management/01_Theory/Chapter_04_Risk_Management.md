# Chapter 4: Risk Management

## Risk Fundamentals

A **risk** is an uncertain event or condition that, if it occurs, has a positive or negative effect on at least one project objective. Risk management is the systematic process of identifying, analyzing, and responding to project risks.

### Risk Categories

| Category | Examples |
|---|---|
| **Technical** | Unproven technology, complex algorithms, performance uncertainty, integration difficulty |
| **Project** | Schedule, budget, resource shortages, scope creep, unrealistic commitments |
| **Business** | Market changes, funding cuts, organizational changes, competition |
| **External** | Regulatory changes, vendor failures, natural disasters, political changes |
| **Known risks** | Identified and analyzed — can be planned for |
| **Unknown risks** | Cannot be identified in advance — need management reserve |

### Risk vs. Issue

| Risk | Issue |
|---|---|
| Uncertain — may or may not occur | Has already occurred |
| Managed proactively | Managed reactively |
| Documented in risk register | Documented in issue log |
| Has probability and impact | Has only impact |

---

## Risk Management Process

```
┌────────────┐   ┌────────────┐   ┌──────────────┐   ┌────────────┐   ┌────────────┐
│ Identify   │──→│  Analyze   │──→│  Prioritize  │──→│   Plan     │──→│  Monitor   │
│            │   │            │   │              │   │ Response   │   │ & Control  │
└────────────┘   └────────────┘   └──────────────┘   └────────────┘   └────────────┘
       ↑                                                                      │
       └──────────────────────── Continuous ──────────────────────────────────┘
```

---

## Risk Identification

### Techniques

| Technique | Description |
|---|---|
| Brainstorming | Team generates risk list; no critique during generation |
| Checklists | Use lists from previous projects and industry standards |
| Interviews | Structured discussions with stakeholders and experts |
| SWOT analysis | Strengths, Weaknesses, Opportunities, Threats |
| Root cause analysis | Identify fundamental sources of risk |
| Assumption analysis | Examine project assumptions for validity |
| Delphi technique | Anonymous expert questionnaire through multiple rounds |
| Past project analysis | Review lessons learned from similar projects |

### Common Software Project Risks (Boehm's Top 10)

| Rank | Risk | Mitigation |
|---|---|---|
| 1 | Personnel shortfalls | Staffing with top talent, cross-training |
| 2 | Unrealistic schedules and budgets | Detailed estimation, incremental development |
| 3 | Wrong function/properties developed | Prototyping, user involvement, walkthroughs |
| 4 | Wrong user interface | Prototyping, early UI reviews |
| 5 | Gold plating | Requirements scrubbing, prioritization |
| 6 | Continuing stream of requirement changes | Change control, incremental development |
| 7 | Shortfalls in externally performed tasks | Vendor audits, benchmarks, contracts |
| 8 | Shortfalls in externally furnished components | Incoming inspection, compatibility testing |
| 9 | Real-time performance shortfalls | Simulation, benchmarking, prototyping |
| 10 | Straining computer science capabilities | Technical analysis, prototyping |

---

## Risk Analysis

### Qualitative Risk Analysis

Uses probability and impact scales (subjective ratings):

**Probability Scale:**

| Rating | Probability | Description |
|---|---|---|
| Very High | > 0.70 | Almost certain to occur |
| High | 0.50–0.70 | More likely than not |
| Medium | 0.30–0.49 | Could go either way |
| Low | 0.10–0.29 | Unlikely but possible |
| Very Low | < 0.10 | Rare |

**Impact Scale:**

| Rating | Schedule | Cost | Quality |
|---|---|---|---|
| Very High | > 20% slip | > 40% overrun | Product unusable |
| High | 10–20% slip | 20–40% overrun | Major features affected |
| Medium | 5–10% slip | 10–20% overrun | Some features affected |
| Low | < 5% slip | < 10% overrun | Minor quality reduction |
| Very Low | Insignificant | Insignificant | Barely noticeable |

### Probability-Impact Matrix

| | Very Low Impact | Low Impact | Medium Impact | High Impact | Very High Impact |
|---|---|---|---|---|---|
| **Very High Prob** | Medium | High | High | Critical | Critical |
| **High Prob** | Low | Medium | High | High | Critical |
| **Medium Prob** | Low | Medium | Medium | High | High |
| **Low Prob** | Low | Low | Medium | Medium | High |
| **Very Low Prob** | Low | Low | Low | Medium | Medium |

### Quantitative Risk Analysis

**Risk Exposure (Expected Monetary Value):**

$$RE = P \times I$$

Where P = probability (0 to 1), I = impact in monetary terms.

| Risk | Probability | Impact ($) | Risk Exposure ($) |
|---|---|---|---|
| Requirements change | 0.50 | 40,000 | 20,000 |
| Key developer leaves | 0.25 | 80,000 | 20,000 |
| Tech doesn't scale | 0.15 | 120,000 | 18,000 |
| Integration failure | 0.40 | 35,000 | 14,000 |
| Vendor delays | 0.30 | 25,000 | 7,500 |
| **Total expected risk** | | | **79,500** |

This total can be added to the project budget as a **contingency reserve**.

### Decision Tree Analysis

```
                              ┌─ Success (0.6): Profit = $100K
  ┌── Option A: Build ────────┤
  │   (Cost: $50K)            └─ Failure (0.4): Loss = -$50K
  │
──┤                           ┌─ Available (0.8): Profit = $30K
  │                           │
  └── Option B: Buy ──────────┤
      (Cost: $20K)            └─ Not suitable (0.2): Extra cost = -$40K
      
EMV(A) = 0.6 × 100K + 0.4 × (-50K) - 50K = 60K - 20K - 50K = -10K
EMV(B) = 0.8 × 30K + 0.2 × (-40K) - 20K = 24K - 8K - 20K = -4K
→ Option B has less negative EMV (less risky)
```

---

## Risk Response Strategies

### For Negative Risks (Threats)

| Strategy | Description | Example |
|---|---|---|
| **Avoid** | Change plan to eliminate the risk entirely | Remove a risky feature from scope |
| **Transfer** | Shift impact to a third party | Buy insurance, outsource to vendor |
| **Mitigate** | Reduce probability or impact | Prototyping to test technology early |
| **Accept** | Acknowledge risk without active response | Set aside contingency reserve |

### For Positive Risks (Opportunities)

| Strategy | Description |
|---|---|
| **Exploit** | Ensure the opportunity is realized |
| **Share** | Partner with a third party to capture the benefit |
| **Enhance** | Increase probability or impact |
| **Accept** | Acknowledge without active pursuit |

---

## Risk Monitoring and Control

| Activity | Description |
|---|---|
| Risk reassessment | Periodic review of identified risks and new risks |
| Risk audits | Examine effectiveness of risk responses |
| Earned value analysis | EVM indicators can signal emerging risks |
| Status meetings | Regular risk review in team meetings |
| Trigger monitoring | Watch for risk trigger events |
| Workaround planning | Unplanned responses to risks that occur without a plan |

### Risk Register (sample entry)

| Field | Content |
|---|---|
| Risk ID | R-003 |
| Description | Key developer may leave during critical phase |
| Category | Project / Personnel |
| Probability | 0.25 (Low-Medium) |
| Impact | High (schedule: 3 weeks delay; cost: $80K) |
| Risk Exposure | $20,000 |
| Response Strategy | Mitigate |
| Mitigation Actions | Cross-training, documentation, retention bonus |
| Trigger | Developer expresses dissatisfaction or receives outside offer |
| Owner | Project Manager |
| Status | Active |

---

## RMMM Plan

The **Risk Mitigation, Monitoring, and Management Plan** consolidates all risk information:

```
For each risk:
├── Mitigation (before risk occurs)
│   ├── Actions to reduce probability
│   └── Actions to reduce impact
├── Monitoring (watch for triggers)
│   ├── Trigger conditions
│   └── Monitoring frequency
└── Management (if risk materializes)
    ├── Contingency plan
    ├── Responsible person
    └── Management reserve allocated
```
