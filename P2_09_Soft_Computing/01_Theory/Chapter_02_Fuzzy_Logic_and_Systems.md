# Chapter 02: Fuzzy Logic and Systems

## Objectives
- Define fuzzy sets and membership functions; perform fuzzy operations.
- Construct fuzzy inference systems (Mamdani/Sugeno) with rule bases.
- Apply fuzzification and defuzzification methods.

## Theory

### Crisp vs Fuzzy Sets
- Crisp: binary membership (0/1). Fuzzy: degree of membership μ ∈ [0, 1].
- Membership functions (MFs): triangular, trapezoidal, Gaussian; parameters encode linguistic terms.

### Fuzzy Operations & Relations
- Complement: μ̄A(x) = 1 − μA(x). Intersection (t‑norm): min/ product; Union (t‑conorm): max/ probabilistic sum.
- Fuzzy relations: R(x, y) with membership over Cartesian product; composition for multi-stage inference.

### Fuzzy Inference Systems (FIS)
- Rule base: IF antecedents (fuzzy predicates) THEN consequents.
- Mamdani FIS: fuzzy outputs aggregated; defuzzify (e.g., centroid).
- Sugeno FIS: consequents are functions (typically linear); outputs are weighted averages.

### Fuzzification & Defuzzification
- Fuzzification: map crisp inputs to MFs.
- Defuzzification: centroid, bisector, mean of maxima, weighted average (Sugeno).

### Design Considerations
- MF selection shapes system behavior; rule coverage and conflict resolution; scaling and normalization.

## Key Terms
- Membership function, t‑norm, t‑conorm, Mamdani, Sugeno, Centroid.

## Quick Revision
- Mamdani → fuzzy outputs; Sugeno → functional outputs.
- Centroid is common defuzzification method.

## Exam Tips
- Sketch MFs for a variable (e.g., temperature: low/medium/high).
- Write 3–4 rules and show defuzzification briefly.

## Practice Questions
1. Design a fuzzy controller for fan speed with temperature and humidity inputs.
2. Compare Mamdani vs Sugeno for real-time control applications.
