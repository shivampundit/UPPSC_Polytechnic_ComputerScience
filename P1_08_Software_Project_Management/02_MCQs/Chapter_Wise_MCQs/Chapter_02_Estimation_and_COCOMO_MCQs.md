# Chapter 02: Estimation & COCOMO — MCQs

1) LOC vs Function Points differ because:
- A. Both measure user functionality
- B. LOC is language-dependent size; FP measures user-visible functionality
- C. FP counts lines of code
- D. LOC ignores languages
- Answer: B — FP abstracts functionality; LOC counts code lines.

2) Function Point components include:
- A. Classes and methods
- B. ILF, EIF, EI, EO, EQ
- C. AON and AOA
- D. CPI and SPI
- Answer: B — Internal/External logical files and transactions.

3) COCOMO I modes:
- A. Agile, Waterfall, Spiral
- B. Organic, Semi-detached, Embedded
- C. Deterministic, Probabilistic, Stochastic
- D. PP, PA, ED
- Answer: B — Project categories influence coefficients.

4) Basic COCOMO effort formula:
- A. PM = a × (KLOC)^b
- B. PM = a × (FP)^b
- C. PM = a × Size × EM
- D. PM = KLOC/FP
- Answer: A — Effort scales nonlinearly with KLOC.

5) COCOMO II effort:
- A. Effort = A × Size^B × ∏ EM_i; B from scale factors
- B. Effort = Size × CPI
- C. Effort = LOC × time
- D. Effort = FP × SPI
- Answer: A — Incorporates cost drivers and scale factors.

6) Scale factors in COCOMO II include:
- A. PREC, FLEX, RESL, TEAM, PMAT
- B. PV, EV, AC, CPI, SPI
- C. o, m, p
- D. WBS levels
- Answer: A — Affect exponent B.

7) Delphi technique is:
- A. Single expert opinion
- B. Structured group estimation with anonymous rounds
- C. A Gantt chart method
- D. A risk register
- Answer: B — Reduces bias via iterative consensus.

8) Putnam (SLIM) model emphasizes:
- A. Actor systems
- B. Rayleigh staffing curve and technology constant
- C. CPI and SPI
- D. AON networks
- Answer: B — Models effort/time with staffing distribution.

9) Function Points are adjusted by:
- A. WBS
- B. GSC/TDI (general system characteristics/total degree of influence)
- C. CPI
- D. LOC multiplier
- Answer: B — Adjust complexity for system attributes.

10) Estimation accuracy improves by:
- A. Ignoring historical data
- B. Combining multiple methods and refining as information grows
- C. Fixing estimates early
- D. Avoiding stakeholder input
- Answer: B — Triangulate and evolve estimates.

**Q11.** Function Point transaction types include:
- A. EI (External Input), EO (External Output), EQ (External inQuiry)
- B. PV, EV, AC
- C. FS, SS, FF, SF
- D. WBS, OBS, RBS
- **Correct Answer:** A  
- **Explanation:** FP counts transactions crossing system boundary; EI updates data, EO/EQ retrieve data (EO with calculations, EQ without).

**Q12.** COCOMO II has __ cost drivers (effort multipliers):
- A. 5
- B. 17
- C. 2
- D. 100
- **Correct Answer:** B  
- **Explanation:** Post-Architecture model uses 17 EMs (Product, Platform, Personnel, Project).

**Q13.** COCOMO reuse model adjusts effort for:
- A. New code only
- B. Design modification (DM%), Code modification (CM%), Integration (IM%)
- C. Testing only
- D. Documentation only
- **Correct Answer:** B  
- **Explanation:** Reuse model accounts for effort to modify and integrate reused components.

**Q14.** Cone of uncertainty means:
- A. Estimates are certain from day one
- B. Estimate range narrows as project progresses (±4x → ±1.25x)
- C. Estimates never change
- D. No planning needed
- **Correct Answer:** B  
- **Explanation:** Early estimates have wide variance; accuracy improves with more information.

**Q15.** Three-point estimation (PERT) formula:
- A. (Optimistic + Pessimistic) / 2
- B. (O + 4M + P) / 6
- C. (O + P) / 3
- D. Most Likely only
- **Correct Answer:** B  
- **Explanation:** Weighted average emphasizing Most Likely estimate 4x.

**Q16.** Monte Carlo simulation for estimation involves:
- A. Single deterministic run
- B. Thousands of simulations with random sampling from distributions
- C. No probability
- D. Only worst-case analysis
- **Correct Answer:** B  
- **Explanation:** Monte Carlo models uncertainty via probabilistic inputs, generates cumulative probability curves.

**Q17.** Story points are:
- A. Absolute time estimates in hours
- B. Relative complexity/effort measure (often Fibonacci: 1,2,3,5,8,13…)
- C. Dollar amounts
- D. Lines of code
- **Correct Answer:** B  
- **Explanation:** Agile teams estimate relative size; velocity converts story points to time capacity.

**Q18.** Velocity in Agile is:
- A. Constant regardless of sprint
- B. Average story points completed per sprint; used for release planning
- C. Code execution speed
- D. Team size
- **Correct Answer:** B  
- **Explanation:** Velocity stabilizes over sprints; projects capacity for upcoming iterations.

**Q19.** Checkpoint (by SPR) is:
- A. Only a risk tool
- B. Estimation and benchmarking tool using industry data
- C. Only a defect tracker
- D. Hardware tool
- **Correct Answer:** B  
- **Explanation:** Checkpoint uses historical benchmarks for software project estimation and risk analysis.

**Q20.** Parametric estimation uses:
- A. Random guesses
- B. Statistical relationships between historical data and variables (e.g., Effort = f(Size, Complexity))
- C. No data
- D. Only expert judgment
- **Correct Answer:** B  
- **Explanation:** Parametric models (COCOMO, Putnam) use mathematical formulas with calibrated parameters.
