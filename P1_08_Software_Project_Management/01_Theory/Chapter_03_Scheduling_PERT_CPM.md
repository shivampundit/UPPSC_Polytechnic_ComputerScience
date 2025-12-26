# Chapter 03: Scheduling, PERT/CPM

## Objectives
- Understand WBS, network diagrams, and Gantt charts
- Apply PERT and CPM to compute critical paths and slack
- Perform resource allocation and leveling

## Theory
### Work Breakdown Structure (WBS)
- Hierarchical decomposition of scope into deliverables → work packages → activities

### Network Planning
- AOA/AON diagrams; dependencies (FS, SS, FF, SF) with leads/lags
- Gantt charts for timeline visualization; milestones; baselines

### PERT (Program Evaluation and Review Technique)
- Three-point estimates: optimistic (o), most likely (m), pessimistic (p)
- Expected time: TE = (o + 4m + p)/6; Variance: σ² = ((p − o)/6)²
- Probability analysis for meeting deadlines

### CPM (Critical Path Method)
- Forward/Backward pass; Early/Late times; Float/Slack
- Critical path: zero float; dictates project duration
- Crashing: reduce duration by adding resources at cost

### Resource Management
- Allocation: assign resources; constraints and calendars
- Leveling: smooth resource usage; resolve over-allocation

## Key Terms
- WBS, AON/AOA, Dependencies, Milestones
- PERT TE/Variance, CPM, Critical path, Slack
- Crashing, Leveling, Baselines

## Quick Revision
- PERT adds uncertainty modeling; CPM focuses on deterministic scheduling
- Critical path drives project duration; zero slack
- Leveling addresses resource over-allocation

## Advanced Topics

### Schedule Network Analysis
- **PDM (Precedence Diagramming Method)**: AON with FS/SS/FF/SF dependencies; leads (+) and lags (−)
- **ADM (Arrow Diagramming Method)**: AOA; dummy activities for logic
- **Schedule compression**: Fast-tracking (parallel critical tasks; adds risk) vs Crashing (add resources at cost)

### PERT Probability & Confidence Intervals
- **Standard deviation of path**: σ_path = √(Σσ²_i) for activities on path
- **Z-score**: Z = (T_target − T_expected) / σ_path
- **Confidence**: P(completion ≤ target) using normal distribution table

### Critical Chain Method (CCM)
- **Buffer management**: Project buffer at end; feeding buffers where non-critical merges into critical
- **Resource contention**: schedule resources first, then add buffers
- **Buffer consumption**: monitor burn rate; triggers corrective action

### Simulation & Monte Carlo
- **Activity duration distributions**: triangular, beta, uniform
- **Simulate thousands of project outcomes**: histogram of completion dates; P90, P50 estimates
- **Identify risks**: activities with high variance impact schedule confidence

### Resource Optimization Techniques
- **Resource leveling**: adjust activity start dates within float to smooth resource usage; may extend duration
- **Resource smoothing**: within fixed duration; adjust resources without changing end date
- **Heuristics**: latest finish time (LFT), minimum slack first, most resources required

### Agile Release & Sprint Planning
- **Velocity-based planning**: historical velocity × #sprints = scope capacity
- **Release burn-down/burn-up**: track remaining story points / completed features over sprints
- **Iteration zero**: infrastructure setup before feature sprints begin
