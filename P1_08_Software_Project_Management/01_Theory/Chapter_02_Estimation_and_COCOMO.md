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

## Exam Tips
- Show a small FP count and adjust with TDI
- Compute COCOMO I effort/time for given KLOC and mode
- List COCOMO II SFs and explain their impact

## Practice Questions
1. Calculate Function Points for a given system snapshot.
2. Estimate effort using COCOMO I (organic) for 10 KLOC.
3. Apply COCOMO II with given EMs and SFs for provided size.
4. Contrast LOC vs Function Points and when to use each.
5. Explain Putnam’s staffing curve implications.
