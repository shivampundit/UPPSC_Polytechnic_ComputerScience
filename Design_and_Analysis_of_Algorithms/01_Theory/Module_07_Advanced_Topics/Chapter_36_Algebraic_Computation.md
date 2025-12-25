# Chapter 36: Algebraic Computation

## 1. Chapter Objective
Understand polynomial arithmetic (add, multiply, divide), efficient evaluation (Horner's), interpolation (Lagrange, Newton), and fast multiplication via FFT; analyze complexities and apply to symbolic computation and signal processing.

## 2. Syllabus Coverage
* Topic: Algebraic Computation  
* Module: 07 (Advanced Topics)

## 3. Conceptual Introduction
Algebraic computation manipulates mathematical objects (polynomials, matrices, symbolic expressions) algorithmically. Polynomials appear in coding theory, signal processing, numerical methods, and complexity theory.

* Big Picture: Efficient polynomial operations underpin FFT-based fast multiplication, error-correcting codes, and cryptography.  
* Why It Matters: Bridging algebra and algorithms enables powerful tools in computer algebra systems, scientific computing, and competitive programming.

## 4. Core Theory Explanation

### A. Polynomial Representation
* Coefficient form: P(x) = Σ aᵢxⁱ for i=0..n. Storage: array of n+1 coefficients.  
* Point-value form: P represented by n+1 pairs (xᵢ, P(xᵢ)). Useful for multiplication and interpolation.

### B. Basic Arithmetic
1. **Addition/Subtraction**: Coefficient-wise; O(n).  
2. **Multiplication (naive)**: (Σ aᵢxⁱ)(Σ bⱼxʲ) = Σ cₖxᵏ where cₖ = Σ aᵢbⱼ (i+j=k). Nested loops → O(n²).  
3. **Division**: Long division or Newton iteration for inverse; O(n²) naive, faster with FFT.

### C. Evaluation (Horner's Method)
P(x₀) = aₙxₙ + ... + a₀ rewritten as ((…((aₙx₀ + aₙ₋₁)x₀ + aₙ₋₂)…)x₀ + a₀).  
One pass from highest to lowest degree; O(n) multiplications and additions. Optimal for single-point evaluation.

### D. Interpolation
Given n+1 points (xᵢ, yᵢ), find unique polynomial P of degree ≤n with P(xᵢ)=yᵢ.
* Lagrange form: P(x) = Σ yᵢ Lᵢ(x) where Lᵢ(x) = Π_{j≠i} (x-xⱼ)/(xᵢ-xⱼ). Complexity: O(n²) evaluation.  
* Newton form: P(x) = a₀ + a₁(x-x₀) + a₂(x-x₀)(x-x₁) + ... Coefficients computed via divided differences; O(n²).  
* Fast interpolation: Use FFT for evaluation at roots of unity; O(n log n) inverse FFT.

### E. Fast Multiplication (FFT Overview)
Convert coefficient → point-value form via DFT at n-th roots of unity (O(n log n)), multiply point-wise (O(n)), convert back via inverse DFT (O(n log n)). Total: O(n log n) vs O(n²) naive.

## 5. Definitions & Key Terminology
* Degree: Highest power with nonzero coefficient.  
* Coefficient form: Standard representation as sum of terms.  
* Point-value form: n+1 evaluations uniquely determine degree-n polynomial.  
* Horner's rule: Efficient single-point evaluation via nested multiplication.  
* Lagrange interpolation: Explicit formula using basis polynomials Lᵢ.  
* Divided differences: Recursive coefficients for Newton interpolation.  
* Roots of unity: Complex numbers ωₙᵏ = e^{2πik/n} used in FFT.

## 6. Visual Learning (Descriptions)
* Horner's method: Nested parentheses diagram showing iterative accumulation.  
* Lagrange basis: Each Lᵢ(x) is 1 at xᵢ and 0 at other sample points.  
* FFT butterfly: Divide-and-conquer structure recursively combining even/odd coefficients.

## 7. Properties and Analysis
1. Addition: O(n).  
2. Naive multiplication: O(n²).  
3. Horner evaluation: O(n) per point; optimal for single point.  
4. Lagrange/Newton interpolation: O(n²) construction; O(n²) evaluation at arbitrary point.  
5. FFT-based multiplication: O(n log n).  
6. Space: O(n) for coefficients or point-value pairs.

## 8. Worked Example (Brief)
Polynomial P(x) = 2x² + 3x + 1; evaluate at x=5 using Horner:  
Start with 2; multiply by 5 → 10, add 3 → 13; multiply by 5 → 65, add 1 → 66. Result: P(5)=66. Steps: 2 multiplications, 2 additions (O(n)).

Interpolation: Given (1,1), (2,4), (3,9); Lagrange form yields P(x) = (unique quadratic through these points).

## 9. Lecturer Notes
* Emphasize duality: coefficient ↔ point-value via evaluation/interpolation.  
* Show FFT intuition: exploit symmetry of roots of unity; defer full FFT details to dedicated chapter.  
* Discuss numerical stability: Horner is stable; Lagrange can suffer from rounding in floating-point.

## 10. Exam-Oriented Highlights
* Prove Horner's method evaluates in O(n) operations.  
* Derive Lagrange interpolation formula and verify uniqueness.  
* Compare naive O(n²) vs FFT O(n log n) multiplication.  
* Discuss applications: polynomial GCD, symbolic differentiation, error-correcting codes.

## 11. Practice Problems
1. Implement Horner's method for polynomial evaluation.  
2. Use Lagrange interpolation for three points; verify by direct substitution.  
3. Multiply two polynomials naively and measure time vs library FFT-based method.  
4. Compute divided differences for Newton interpolation.

## 12. Real-World Applications
* Computer algebra systems (Mathematica, Maple).  
* Error-correcting codes (Reed-Solomon).  
* Signal processing (convolution via FFT-based polynomial multiplication).  
* Numerical methods (root finding, integration via polynomial approximation).

## 13. Summary
Algebraic computation provides efficient algorithms for polynomial manipulation. Horner's rule optimizes evaluation; interpolation reconstructs polynomials from samples; FFT enables fast multiplication. Master these for symbolic and numerical applications.


---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
