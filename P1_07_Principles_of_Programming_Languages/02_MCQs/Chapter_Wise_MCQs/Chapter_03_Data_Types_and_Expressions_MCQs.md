# Chapter 03: Data Types & Expressions — MCQs

**Q1.** Which is NOT a primitive data type in many languages?
A. Integer  
B. Boolean  
C. String  
D. Class

Correct Answer: D  
Explanation: Class is a composite/abstract type.

**Q2.** Arrays are best described as:
A. Heterogeneous, unordered collections  
B. Homogeneous, indexed sequences  
C. Key-value maps  
D. Linked structures

Correct Answer: B  
Explanation: Arrays are contiguous indexed elements.

**Q3.** A union type allows:
A. Simultaneous storage of multiple fields  
B. One of several alternative representations at a time  
C. Methods only for one variant  
D. No type safety

Correct Answer: B  
Explanation: Variant types store one alternative.

**Q4.** Short-circuit evaluation applies to:
A. Arithmetic operators  
B. Logical operators (&&, ||)  
C. Bitwise operators  
D. Assignment operators

Correct Answer: B  
Explanation: Logical ops may skip RHS evaluation.

**Q5.** Type coercion is:
A. Disallowed in strong typing always  
B. Automatic conversion between compatible types  
C. Manual conversion via casts only  
D. Runtime only

Correct Answer: B  
Explanation: Implicit conversions may be allowed.

**Q6.** Operator precedence ensures:
A. Unique parse trees for any grammar  
B. Deterministic evaluation order for mixed operators  
C. Faster compilation  
D. Smaller binaries

Correct Answer: B  
Explanation: Clarifies binding strength among operators.

**Q7.** Strings are commonly:
A. Immutable sequences of characters  
B. Mutable arrays of bits  
C. Single numeric values  
D. Heap-only structures

Correct Answer: A  
Explanation: Many languages use immutable strings.

**Q8.** Pattern matching is typical of:
A. Purely imperative languages only  
B. Functional languages and modern multi-paradigm languages  
C. Assembly languages  
D. SQL

Correct Answer: B  
Explanation: Widespread in FP/OOP hybrids.

**Q9.** Expression purity means:
A. No variables allowed  
B. No side effects; deterministic results  
C. Randomized outputs for testing  
D. Stack-only execution

Correct Answer: B  
Explanation: Pure expressions depend only on inputs.

**Q10.** Mixed-mode assignment refers to:
A. Assigning multiple variables at once  
B. Assigning different types with implicit conversions  
C. Assigning within conditional statements  
D. Parallel assignment only

Correct Answer: B  
Explanation: E.g., int ← float with coercion.

**Q11.** Algebraic data types (ADTs) are composed of:
A. Products and sums (tuples and variants)  
B. Only classes  
C. Only interfaces  
D. Pointers

Correct Answer: A  
Explanation: Product types combine; sum types choose one alternative.

**Q12.** Tagged unions improve safety by:
A. Disabling pattern matching  
B. Carrying a discriminator with the data  
C. Forcing boxing  
D. Using only pointers

Correct Answer: B  
Explanation: Tag indicates which variant is active.

**Q13.** Overflow behavior is:
A. Always trapped  
B. Either trapping or wraparound depending on language/runtime  
C. Impossible on integers  
D. Only for floats

Correct Answer: B  
Explanation: Some languages trap; others wrap modulo 2^n.

**Q14.** Short-circuit has semantic impact because:
A. Changes parse tree  
B. May skip side-effecting RHS  
C. Disables exceptions  
D. Lowers precedence

Correct Answer: B  
Explanation: Order of evaluation affects effects.

**Q15.** Type inference (Hindley–Milner) requires:
A. Nominal types  
B. Unification over type variables  
C. Dynamic typing  
D. CPS

Correct Answer: B  
Explanation: Solver unifies constraints to deduce types.

**Q16.** Structural pattern matching matches on:
A. Names only  
B. Shape of data and destructures  
C. Addresses  
D. GC roots

Correct Answer: B  
Explanation: Deconstructors extract fields for matching.

**Q17.** Immutability helps concurrency by:
A. Forbidding threads  
B. Eliminating data races on shared data  
C. Forcing locks  
D. Using busy-wait

Correct Answer: B  
Explanation: No mutation removes need for synchronization for that data.

**Q18.** IEEE-754 NaN comparisons are:
A. Always true  
B. Always false for equality  
C. Implementation-defined  
D. Same as integers

Correct Answer: B  
Explanation: NaN != NaN; must use isnan.

**Q19.** Byte order affects:
A. Syntax  
B. External binary representation (endianness)  
C. Parsing tables  
D. Regex

Correct Answer: B  
Explanation: Endianness matters for serialization/FFI.

**Q20.** Option/Maybe types primarily help avoid:
A. Exceptions  
B. Null dereferences by making absence explicit  
C. GC pauses  
D. Overflow

Correct Answer: B  
Explanation: Types encode presence/absence explicitly.
