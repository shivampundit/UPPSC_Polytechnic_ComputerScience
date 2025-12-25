# Chapter 04: Control Structures — MCQs

1) Which statement offers multi-way selection in many languages?
- A. if-else
- B. switch/case
- C. while
- D. for
- Answer: B — switch/case enables branching by value/pattern.

2) Tail recursion optimization can:
- A. Always convert any recursion to iteration
- B. Optimize specific tail calls to reuse stack frames
- C. Remove all recursion
- D. Cause undefined behavior
- Answer: B — Tail calls can be optimized where supported.

3) A loop invariant helps to:
- A. Randomize iterations
- B. Prove correctness of loops
- C. Improve parsing
- D. Allocate memory
- Answer: B — Used in axiomatic reasoning.

4) Guarded commands are associated with:
- A. Dijkstra’s language design and non-deterministic selection
- B. C++ templates
- C. Java exceptions
- D. Prolog facts
- Answer: A — Dijkstra introduced guarded commands.

5) Pattern matching can replace:
- A. Switch/case on variant types
- B. Arithmetic expressions
- C. Garbage collection
- D. Parsing tables
- Answer: A — More expressive multi-way matching.

6) An iterator/generator provides:
- A. Compile-time type inference only
- B. A stateful sequence abstraction for iteration
- C. AST construction
- D. VM bytecode optimization
- Answer: B — Encapsulates traversal logic.

7) Exceptions are preferable over error codes when:
- A. Performance is irrelevant
- B. Control flow requires unwinding across frames reliably
- C. Errors are always local
- D. Types are dynamic
- Answer: B — Structured error handling across call chains.

8) A `for` loop vs `while` loop difference is:
- A. `for` cannot be infinite
- B. `for` often bundles init/condition/update; `while` uses condition only
- C. `while` is always faster
- D. `for` is only in Python
- Answer: B — Syntax convenience differs.

9) Continuations conceptually represent:
- A. Heap allocation
- B. The rest of computation at a point
- C. VM instruction sets
- D. Parse stacks
- Answer: B — CPS transforms control flow.

10) A `break` statement typically:
- A. Exits from the current loop or switch
- B. Deletes memory
- C. Changes operator precedence
- D. Triggers GC
- Answer: A — Transfers control out of the construct.
