# Chapter 04: Control Structures — MCQs

**Q1.** Which statement offers multi-way selection in many languages?
A. if-else  
B. switch/case  
C. while  
D. for

Correct Answer: B  
Explanation: switch/case enables branching by value/pattern.

**Q2.** Tail recursion optimization can:
A. Always convert any recursion to iteration  
B. Optimize specific tail calls to reuse stack frames  
C. Remove all recursion  
D. Cause undefined behavior

Correct Answer: B  
Explanation: Tail calls can be optimized where supported.

**Q3.** A loop invariant helps to:
A. Randomize iterations  
B. Prove correctness of loops  
C. Improve parsing  
D. Allocate memory

Correct Answer: B  
Explanation: Used in axiomatic reasoning.

**Q4.** Guarded commands are associated with:
A. Dijkstra’s language design and non-deterministic selection  
B. C++ templates  
C. Java exceptions  
D. Prolog facts

Correct Answer: A  
Explanation: Dijkstra introduced guarded commands.

**Q5.** Pattern matching can replace:
A. Switch/case on variant types  
B. Arithmetic expressions  
C. Garbage collection  
D. Parsing tables

Correct Answer: A  
Explanation: More expressive multi-way matching.

**Q6.** An iterator/generator provides:
A. Compile-time type inference only  
B. A stateful sequence abstraction for iteration  
C. AST construction  
D. VM bytecode optimization

Correct Answer: B  
Explanation: Encapsulates traversal logic.

**Q7.** Exceptions are preferable over error codes when:
A. Performance is irrelevant  
B. Control flow requires unwinding across frames reliably  
C. Errors are always local  
D. Types are dynamic

Correct Answer: B  
Explanation: Structured error handling across call chains.

**Q8.** A `for` loop vs `while` loop difference is:
A. `for` cannot be infinite  
B. `for` often bundles init/condition/update; `while` uses condition only  
C. `while` is always faster  
D. `for` is only in Python

Correct Answer: B  
Explanation: Syntax convenience differs.

**Q9.** Continuations conceptually represent:
A. Heap allocation  
B. The rest of computation at a point  
C. VM instruction sets  
D. Parse stacks

Correct Answer: B  
Explanation: CPS transforms control flow.

**Q10.** A `break` statement typically:
A. Exits from the current loop or switch  
B. Deletes memory  
C. Changes operator precedence  
D. Triggers GC

Correct Answer: A  
Explanation: Transfers control out of the construct.

**Q11.** `continue` in loops:
A. Exits loop  
B. Skips to next iteration  
C. Jumps to function end  
D. Triggers exception

Correct Answer: B  
Explanation: It bypasses remainder of current iteration.

**Q12.** Short-circuiting is essential when RHS has:
A. No side effects  
B. Side effects or expensive computation  
C. Only constants  
D. Type annotations

Correct Answer: B  
Explanation: Avoids unnecessary evaluation.

**Q13.** Tail-call elimination requires:
A. Mutual recursion only  
B. Call in tail position with no pending work  
C. Optimizing compiler disabled  
D. Dynamic types

Correct Answer: B  
Explanation: No further computation after the call.

**Q14.** Exceptions unwind stack via:
A. Goto tables  
B. Stack unwinding and handler search  
C. Type erasure  
D. CPS only

Correct Answer: B  
Explanation: Runtime locates nearest handler matching type.

**Q15.** Deterministic `finally`/defer blocks are used to:
A. Allocate memory  
B. Guarantee cleanup regardless of normal/exceptional exit  
C. Optimize loops  
D. Change operator precedence

Correct Answer: B  
Explanation: Ensures resources are released.

**Q16.** Pattern matching with guards adds:
A. Worse readability  
B. Boolean conditions on cases  
C. Pointer arithmetic  
D. Regex support only

Correct Answer: B  
Explanation: Guards refine case selection.

**Q17.** `yield` creates:
A. Threads  
B. Generators/coroutines yielding values lazily  
C. Classes  
D. Exceptions

Correct Answer: B  
Explanation: `yield` suspends/resumes function execution.

**Q18.** For-comprehensions map to:
A. SQL only  
B. Map/flatMap/filter chains  
C. Assembly loops  
D. GC passes

Correct Answer: B  
Explanation: Syntactic sugar for sequence transformations.

**Q19.** Non-deterministic choice is useful to model:
A. Deterministic loops  
B. Search/backtracking semantics  
C. GC  
D. Type erasure

Correct Answer: B  
Explanation: Explores alternatives via backtracking.

**Q20.** `with`/RAII scope-bound resource management ensures:
A. Lazy evaluation  
B. Deterministic release at scope exit  
C. Dynamic linking  
D. SSA form

Correct Answer: B  
Explanation: Encapsulates acquire/release lifetimes.
