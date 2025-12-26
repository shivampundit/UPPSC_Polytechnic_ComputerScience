# Chapter 02: Estimation & COCOMO

## Objectives
- Learn effort/cost estimation techniques and models
- Understand size measures: LOC and Function Points
- Apply COCOMO I/II for effort and schedule estimation

## Theory
### Estimation Basics
- Top-down vs bottom-up; expert judgment; analogy; Delphi
- Size Measures:
  - LOC: lines of code (language-dependent)
  - Function Points: user functionality (ILF/EIF/EO/EI/EQ) adjusted by GSCs/TDI

### COCOMO I (Basic/Intermediate/Detailed)
- Effort (PM) = a × (KLOC)^b; Time (TDEV) = c × (PM)^d
- Modes: Organic, Semi-detached, Embedded
- Intermediate adds cost drivers; detailed adds phase-wise attribution

### COCOMO II
- Stages: Early Design, Post-Architecture
- Effort = A × (Size)^B × ∏ EM_i; B = 0.91 + 0.01 × Σ SF_i
- Cost Drivers (EM): RCPX, RUSE, RISK, RELY, DATA, CPLX, PCON, APEX, etc.
- Scale Factors (SF): PREC, FLEX, RESL, TEAM, PMAT

### Putnam (SLIM) Model
- Rayleigh curve staffing; effort relates to size and technology constant

## Key Terms
- LOC, Function Points, GSC, TDI
- Cost drivers (EM), Scale factors (SF)
- Organic/Semi-detached/Embedded, Post-Architecture

## Quick Revision
- Function Points capture user-visible functionality
- COCOMO II: Effort = A × Size^B × product of EMs; B from SFs
- Modes and drivers significantly affect estimates

## Advanced Topics

### Function Point Analysis Deep Dive
- **Transaction types**: External Input (EI), External Output (EO), External Inquiry (EQ)
- **File types**: Internal Logical File (ILF), External Interface File (EIF)
- **Complexity weighting**: Simple/Average/Complex → different FP counts
- **Adjusted FP**: Unadjusted FP × Value Adjustment Factor (VAF); VAF = 0.65 + 0.01 × TDI
- **TDI (Total Degree of Influence)**: 14 General System Characteristics (0-5 each) → max 70

### COCOMO II Model Details
- **Application Composition**: Object Points for prototyping/4GL
- **Early Design**: 7 drivers; rough sizing; Pre-Architecture stage
- **Post-Architecture**: 17 cost drivers + 5 scale factors; detailed estimates
- **Size**: KLOC or Function Points converted; reuse adjustments
- **Scale Factors (SF)**: PREC (precedentedness), FLEX (development flexibility), RESL (risk resolution), TEAM (team cohesion), PMAT (process maturity)
- **Effort Multipliers (EM)**: categories: Product (RELY, DATA, CPLX, RUSE, DOCU), Platform (TIME, STOR, PVOL), Personnel (ACAP, PCAP, PCON, APEX, PLEX, LTEX), Project (TOOL, SITE, SCED)
- **Reuse model**: adjust for Design Modification (DM), Code Modification (CM), Integration (IM)

### Other Estimation Models
- **Putnam (SLIM)**: Effort = (Size / C_K)^3 / t_d^4; Rayleigh staffing curve; Manpower Buildup Index (MBI)
- **Checkpoint (SPR)**: data-driven; large historical database; multivariate regression
- **SEER-SEM**: simulation-based; Monte Carlo for uncertainty

### Estimation Techniques Comparison
- **Expert Judgment**: fast; subject to bias; Delphi method mitigates
- **Analogy**: compare to past projects; similarity metrics
- **Bottom-up**: WBS → estimate each task → roll up; accurate but time-consuming
- **Top-down**: high-level apportionment; faster but less accurate
- **Parametric (algorithmic)**: COCOMO, FP-based; repeatable, calibrated

### Uncertainty & Contingency
- **Cone of Uncertainty**: estimate accuracy improves as project progresses (±4x early → ±1.25x post-arch)
- **Three-point estimates**: Optimistic, Most Likely, Pessimistic; PERT mean = (O + 4M + P)/6
- **Monte Carlo simulation**: probability distributions for inputs; simulate to get effort/schedule distribution
- **Contingency reserves**: buffer for known-unknowns; management reserves for unknown-unknowns

### Velocity & Story Points (Agile)
- **Story Points**: relative sizing (Fibonacci sequence); effort + complexity + uncertainty
- **Velocity**: SP completed per sprint; historical average guides capacity
- **Burn-down/Burn-up charts**: track remaining/completed work over time
- **Release planning**: velocity × sprints → scope feasible for target date
