# Chapter 10: Programming Language Design Trends — MCQs

**Q1.** Gradual typing refers to:
A. Removing types from languages  
B. Mixing static and dynamic typing with optional annotations  
C. Strong typing only  
D. Weak typing only

Correct Answer: B  
Explanation: Optional annotations enable static checks where provided.

**Q2.** Pattern matching in mainstream OOP languages indicates:
A. FP influence on design trends  
B. Removal of polymorphism  
C. No more exceptions  
D. No need for generics

Correct Answer: A  
Explanation: Cross-paradigm features being adopted.

**Q3.** Ownership/borrowing models (e.g., Rust) primarily target:
A. Faster parsing  
B. Memory safety without GC  
C. Dynamic typing  
D. VM-only execution

Correct Answer: B  
Explanation: Enforce lifetimes and aliasing constraints.

**Q4.** Algebraic data types and enums with payloads:
A. Exist only in Haskell  
B. Are appearing in multi-paradigm languages (Swift/Kotlin)  
C. Are deprecated  
D. Prevent pattern matching

Correct Answer: B  
Explanation: ADTs add safety and model states precisely.

**Q5.** Concurrency trends emphasize:
A. Shared mutable state with locks everywhere  
B. Async/await and message passing for scalability  
C. Global variables for speed  
D. Disabling threads

Correct Answer: B  
Explanation: Structured concurrency and actor-like models.

**Q6.** Meta-programming and macros are used to:
A. Replace compilers  
B. Generate code, reduce boilerplate, and create DSLs  
C. Disable types  
D. Remove performance

Correct Answer: B  
Explanation: Powerful compile-time and program transformation.

**Q7.** Null-safety features (e.g., Option/Maybe) aim to:
A. Encourage null dereferences  
B. Eliminate null-related runtime errors through types  
C. Make code slower  
D. Remove GC

Correct Answer: B  
Explanation: Encode absence explicitly in type systems.

**Q8.** Interoperability in language ecosystems prioritizes:
A. Isolation from other runtimes  
B. FFI, bridges, and package managers  
C. Removing libraries  
D. No tooling

Correct Answer: B  
Explanation: Enables cross-language integration.

**Q9.** Records/data classes primarily improve:
A. Parsing  
B. Boilerplate reduction and immutability by default  
C. VM instruction sets  
D. Memory leaks

Correct Answer: B  
Explanation: Concise, often immutable value types.

**Q10.** Multi-target compilation (WASM, JVM, native) enables:
A. Less portability  
B. Broader deployment options across platforms  
C. Removing optimization  
D. Only web apps

Correct Answer: B  
Explanation: Compile once, deploy widely.

**Q11.** Effect systems aim to:
A. Remove types  
B. Track side effects in types for safer composition  
C. Disable exceptions  
D. Force dynamic typing

Correct Answer: B  
Explanation: Effects annotate functions with behaviors (IO, state).

**Q12.** Hygienic macros (e.g., Racket) prevent:
A. Compilation  
B. Variable capture by preserving lexical scope  
C. Type inference  
D. Optimization

Correct Answer: B  
Explanation: Avoids accidental name clashes in macro expansion.

**Q13.** Dependent types enable:
A. Types depending on values for stronger correctness proofs  
B. Dynamic typing  
C. Macro hygiene  
D. JIT compilation

Correct Answer: A  
Explanation: Express invariants (e.g., vector length) at type level.

**Q14.** Typed holes (e.g., Haskell/Idris) provide:
A. Runtime exceptions  
B. Compiler guidance on expected types during development  
C. Faster parsing  
D. GC hints

Correct Answer: B  
Explanation: Improves iterative programming with precise type info.

**Q15.** Ownership + GC hybrids aim to:
A. Eliminate performance  
B. Combine deterministic memory safety with garbage collection flexibility  
C. Remove borrow checking  
D. Disable FFI

Correct Answer: B  
Explanation: Balance safety, ergonomics, and performance.

**Q16.** Verified compilers (e.g., CompCert) focus on:
A. Faster code only  
B. Formal correctness proofs of compilation passes  
C. More macros  
D. Dynamic dispatch

Correct Answer: B  
Explanation: Machine-checked proofs of semantics preservation.

**Q17.** WASI for WebAssembly provides:
A. No system interface  
B. A modular, secure system API for non-browser environments  
C. GC integration  
D. Dynamic typing

Correct Answer: B  
Explanation: Enables WASM to target servers and CLIs.

**Q18.** Gradual effect typing would allow:
A. Effects to be ignored  
B. Optional effect annotations with incremental checking  
C. Only dynamic effects  
D. Only static effects

Correct Answer: B  
Explanation: Mirrors gradual typing for side effects.

**Q19.** Modern DSL design trends include:
A. Monolithic language cores  
B. Embedded DSLs leveraging host language types/macros  
C. No types  
D. No tooling

Correct Answer: B  
Explanation: EDSLs reuse host compiler and ecosystem.

**Q20.** Safety in systems programming languages increasingly relies on:
A. Undef behavior tolerance  
B. Ownership, lifetimes, and capability-based APIs  
C. Global mutable state  
D. Reflection only

Correct Answer: B  
Explanation: Prevents classes of bugs at compile time.
