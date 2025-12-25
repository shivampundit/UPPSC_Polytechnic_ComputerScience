# Chapter 37: Fast Fourier Transform - MCQs

## Level 1: Basic / Conceptual

**Q1. What is the Fast Fourier Transform (FFT)?**

A. A slow algorithm for computing DFT  
B. An efficient algorithm to compute Discrete Fourier Transform in O(n log n) time  
C. An algorithm for sorting  
D. A matrix multiplication algorithm

**Correct Answer:** B  
**Explanation:**  
FFT is an efficient algorithm that computes the Discrete Fourier Transform (DFT) in O(n log n) time instead of O(n²).  
**Difficulty Level:** Easy

---

**Q2. The time complexity of naive DFT computation is:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(n!)

**Correct Answer:** C  
**Explanation:**  
Naive DFT computes n frequency components, each requiring O(n) operations (sum of n terms), giving O(n²) total complexity.  
**Difficulty Level:** Easy

---

**Q3. FFT reduces complexity from O(n²) to:**

A. O(n)  
B. O(n log n)  
C. O(log n)  
D. O(n² log n)

**Correct Answer:** B  
**Explanation:**  
FFT achieves O(n log n) complexity using divide-and-conquer, recursively splitting the DFT into smaller sub-problems.  
**Difficulty Level:** Easy

---

**Q4. The most common FFT algorithm is:**

A. Bubble sort FFT  
B. Cooley-Tukey algorithm  
C. Dijkstra's FFT  
D. Kruskal's FFT

**Correct Answer:** B  
**Explanation:**  
Cooley-Tukey (1965) is the most widely used FFT algorithm, employing divide-and-conquer with decimation in time or frequency.  
**Difficulty Level:** Easy

---

**Q5. FFT typically requires input size n to be:**

A. Prime number  
B. Odd number  
C. Power of 2  
D. Any integer

**Correct Answer:** C  
**Explanation:**  
Radix-2 FFT (most common) requires n = 2^k for efficient recursive splitting. Padding with zeros is used if n is not a power of 2.  
**Difficulty Level:** Easy

---

**Q6. The roots of unity used in FFT are:**

A. Square roots of 1  
B. nth roots of unity: e^(2πik/n) for k=0,1,...,n-1  
C. Cube roots  
D. Random complex numbers

**Correct Answer:** B  
**Explanation:**  
FFT uses nth roots of unity ω_n^k = e^(2πik/n), which satisfy (ω_n^k)^n = 1, enabling efficient DFT computation.  
**Difficulty Level:** Easy

---

**Q7. A primary application of FFT is:**

A. Sorting arrays  
B. Fast polynomial multiplication  
C. Finding shortest paths  
D. Database indexing

**Correct Answer:** B  
**Explanation:**  
FFT enables polynomial multiplication in O(n log n) by converting to point-value form, multiplying, and converting back via inverse FFT.  
**Difficulty Level:** Easy

---

**Q8. The inverse FFT (IFFT) has complexity:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(2^n)

**Correct Answer:** B  
**Explanation:**  
IFFT uses the same algorithm as FFT with conjugate roots of unity and normalization, maintaining O(n log n) complexity.  
**Difficulty Level:** Easy

---

**Q9. In the DFT formula X_k = Σ(x_n × e^(-2πikn/N)), the term e^(-2πikn/N) is:**

A. Real number  
B. Complex exponential (twiddle factor)  
C. Integer  
D. Zero

**Correct Answer:** B  
**Explanation:**  
The complex exponential e^(-2πikn/N) (called twiddle factor) represents rotation in the complex plane, central to DFT computation.  
**Difficulty Level:** Easy

---

**Q10. FFT is used in signal processing for:**

A. Time-domain to frequency-domain conversion  
B. Only compression  
C. Encryption  
D. Sorting signals

**Correct Answer:** A  
**Explanation:**  
FFT transforms time-domain signals to frequency-domain, enabling spectral analysis, filtering, and compression in signal/image processing.  
**Difficulty Level:** Easy

## Level 2: Intermediate / Application

**Q11. In Cooley-Tukey radix-2 FFT, we recursively split into:**

A. Three equal parts  
B. Even-indexed and odd-indexed elements  
C. First half and second half  
D. Random partitions

**Correct Answer:** B  
**Explanation:**  
Radix-2 FFT uses decimation-in-time: split input into even-indexed (x_0, x_2, ...) and odd-indexed (x_1, x_3, ...) elements.  
**Difficulty Level:** Medium

---

**Q12. For multiplying two polynomials of degree n-1 using FFT:**

A. Evaluate at n points  
B. Evaluate at 2n points (or pad to next power of 2)  
C. Evaluate at n² points  
D. No evaluation needed

**Correct Answer:** B  
**Explanation:**  
Product has degree 2n-2, requiring at least 2n-1 points. We pad to next power of 2 (≥2n) for efficient FFT.  
**Difficulty Level:** Medium

---

**Q13. The recurrence relation for FFT time complexity is:**

A. T(n) = 2T(n/2) + O(1)  
B. T(n) = 2T(n/2) + O(n)  
C. T(n) = T(n/2) + O(n)  
D. T(n) = T(n-1) + O(n)

**Correct Answer:** B  
**Explanation:**  
FFT splits into two subproblems of size n/2, then combines in O(n) time: T(n) = 2T(n/2) + O(n) = O(n log n) by Master Theorem.  
**Difficulty Level:** Medium

---

**Q14. Bit-reversal permutation in FFT is used for:**

A. Encryption  
B. Arranging input/output in iterative FFT  
C. Compression  
D. Random shuffling

**Correct Answer:** B  
**Explanation:**  
Iterative FFT requires input in bit-reversed order: index i maps to reverse of i's binary representation, enabling in-place computation.  
**Difficulty Level:** Medium

---

**Q15. For FFT on real-valued input of size n, the output has:**

A. All real values  
B. n complex values with conjugate symmetry  
C. All imaginary values  
D. Random complex values

**Correct Answer:** B  
**Explanation:**  
Real input yields Hermitian symmetric output: X_{n-k} = conjugate(X_k), so we can compute only n/2+1 unique values.  
**Difficulty Level:** Medium

---

**Q16. Convolution in time domain corresponds to what in frequency domain?**

A. Addition  
B. Pointwise multiplication  
C. Division  
D. Convolution again

**Correct Answer:** B  
**Explanation:**  
Convolution theorem: time-domain convolution equals frequency-domain pointwise multiplication. FFT enables fast convolution via this property.  
**Difficulty Level:** Medium

---

**Q17. To multiply two n-digit integers using FFT, complexity is:**

A. O(n)  
B. O(n log n)  
C. O(n log n log log n)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
Schönhage-Strassen algorithm uses FFT for integer multiplication in O(n log n log log n), where n is number of digits.  
**Difficulty Level:** Medium

---

**Q18. The "butterfly" operation in FFT refers to:**

A. Random computation  
B. Basic computation unit combining two values using twiddle factors  
C. Sorting step  
D. Input reading

**Correct Answer:** B  
**Explanation:**  
Butterfly operation: compute X = A + ω×B and Y = A - ω×B, the fundamental building block visualized as butterfly diagram.  
**Difficulty Level:** Medium

---

**Q19. Bluestein's algorithm allows FFT for:**

A. Only powers of 2  
B. Arbitrary input sizes (not restricted to powers of 2)  
C. Only prime sizes  
D. Only even sizes

**Correct Answer:** B  
**Explanation:**  
Bluestein's (Chirp-Z) algorithm computes DFT for any size n by converting to convolution, enabling FFT usage on non-power-of-2 inputs.  
**Difficulty Level:** Medium

---

**Q20. In 2D FFT for image processing, we:**

A. Apply 1D FFT to rows, then to columns  
B. Cannot use FFT on images  
C. Only process rows  
D. Use different algorithm

**Correct Answer:** A  
**Explanation:**  
2D FFT decomposes into 1D FFTs: apply FFT to each row, then apply FFT to each column of the result, giving O(n² log n) for n×n image.  
**Difficulty Level:** Medium

## Level 3: Advanced / Analytical

**Q21. The primitive nth root of unity ω_n satisfies which key property?**

A. ω_n^n = 1 and ω_n^k ≠ 1 for 0 < k < n  
B. ω_n = 1  
C. ω_n^2 = 1  
D. ω_n is real

**Correct Answer:** A  
**Explanation:**  
Primitive nth root: ω_n = e^(2πi/n) satisfies ω_n^n = 1 and has minimal period n, generating all nth roots via powers ω_n^k.  
**Difficulty Level:** Hard

---

**Q22. The "cancellation lemma" in FFT states:**

A. ω_{2n}^{2k} = ω_n^k  
B. ω_n^k = 0  
C. ω_n^k = 1 for all k  
D. Roots cancel to zero

**Correct Answer:** A  
**Explanation:**  
Cancellation: squaring the (2n)th root gives the nth root: ω_{2n}^{2k} = e^(2πi×2k/2n) = e^(2πik/n) = ω_n^k, enabling recursive FFT.  
**Difficulty Level:** Hard

---

**Q23. The "halving lemma" states:**

A. ω_n^{k+n/2} = -ω_n^k  
B. ω_n^k = ω_{n/2}^k  
C. Roots are halved  
D. n must be halved

**Correct Answer:** A  
**Explanation:**  
Halving: ω_n^{k+n/2} = ω_n^k × ω_n^{n/2} = ω_n^k × e^(πi) = -ω_n^k, allowing efficient combination of even/odd DFTs.  
**Difficulty Level:** Hard

---

**Q24. For FFT on data with symmetry (real and even), the result is:**

A. All imaginary  
B. Real and even  
C. Complex  
D. Random

**Correct Answer:** B  
**Explanation:**  
Real even input ⇒ real even output (DCT-II relation). Symmetry properties enable specialized efficient transforms like DCT.  
**Difficulty Level:** Hard

---

**Q25. The Number Theoretic Transform (NTT) differs from FFT by:**

A. Using modular arithmetic with finite fields instead of complex numbers  
B. Being slower  
C. Not computing transforms  
D. Using real numbers only

**Correct Answer:** A  
**Explanation:**  
NTT performs FFT-like transform over finite field (mod prime p), avoiding floating-point errors, useful for exact integer/polynomial arithmetic.  
**Difficulty Level:** Hard

---

**Q26. In-place iterative FFT requires space:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(1) auxiliary space

**Correct Answer:** A  
**Explanation:**  
In-place FFT overwrites input array with output, using O(n) space for data. Auxiliary space for indices/twiddles is O(log n) or precomputed O(n).  
**Difficulty Level:** Hard

---

**Q27. The Cooley-Tukey algorithm generalization for radix-r (r-prime factor) has complexity:**

A. O(n log_r n)  
B. O(n²)  
C. O(r × n log n)  
D. O(n)

**Correct Answer:** A  
**Explanation:**  
Radix-r FFT splits into r subproblems at each level: T(n) = r×T(n/r) + O(n), giving O(n log_r n) = O(n log n) regardless of radix.  
**Difficulty Level:** Hard

---

**Q28. Winograd FFT achieves:**

A. Fewer multiplications than Cooley-Tukey, more additions  
B. More multiplications  
C. Same complexity  
D. No improvement

**Correct Answer:** A  
**Explanation:**  
Winograd's algorithm minimizes multiplications (most expensive) at cost of more additions, beneficial when multiplication dominates computation time.  
**Difficulty Level:** Hard

---

**Q29. For computing DFT of length n = p (prime), the complexity using FFT is:**

A. O(n)  
B. O(n log n) using Bluestein or Rader's algorithm  
C. O(n²)  
D. Cannot use FFT

**Correct Answer:** B  
**Explanation:**  
Rader's algorithm converts prime-length DFT to circular convolution, solvable via FFT in O(n log n), or use Bluestein's O(n log n).  
**Difficulty Level:** Hard

---

**Q30. The relationship between DFT matrix (Vandermonde matrix) and FFT is:**

A. FFT computes DFT matrix multiplication in O(n²) time  
B. FFT exploits structure to compute matrix-vector product in O(n log n)  
C. They are unrelated  
D. FFT is slower than matrix multiplication

**Correct Answer:** B  
**Explanation:**  
DFT is matrix-vector product with Vandermonde matrix (entries ω_n^{jk}). FFT algorithm exploits symmetry/structure to reduce O(n²) to O(n log n).  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 36](Chapter_36_Branch_and_Bound.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 38](Chapter_38_String_Matching.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
