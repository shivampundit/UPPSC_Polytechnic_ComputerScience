# Chapter 08: Exception Handling — MCQs

**Q1.** Exceptions are preferable when:
A. Errors are part of normal return values  
B. Errors require unwinding and centralized handling  
C. Performance must be maximized at all costs  
D. Types are dynamic

Correct Answer: B  
Explanation: Structure error flow across call boundaries.

**Q2.** Checked vs unchecked exceptions mainly differ by:
A. Runtime vs compile-time enforcement  
B. GC vs no GC  
C. Parsing style  
D. VM brand

Correct Answer: A  
Explanation: Checked must be declared/handled at compile time.

**Q3.** Finally blocks execute:
A. Only when no exception  
B. On both normal completion and exceptions  
C. Never when exceptions occur  
D. Only on VM shutdown

Correct Answer: B  
Explanation: Guarantees cleanup.

**Q4.** Throwing exceptions for control flow:
A. Is recommended for regular loops  
B. Is discouraged; exceptions should represent exceptional conditions  
C. Required in functional languages  
D. Required in logic languages

Correct Answer: B  
Explanation: Use for error conditions, not routine control.

**Q5.** Stack unwinding means:
A. Expanding the heap  
B. Popping activation records to find a handler  
C. Parsing tokens  
D. Optimizing bytecode

Correct Answer: B  
Explanation: Search handlers while unwinding.

**Q6.** Resource acquisition is initialization (RAII) couples:
A. Memory with parsing  
B. Resource lifetime with object lifetime for automatic cleanup  
C. Exceptions with coercion  
D. VM with IR

Correct Answer: B  
Explanation: Deterministic cleanup via destructors.

**Q7.** Retrying on exception is suitable when:
A. Error is transient (e.g., I/O)  
B. Error is logical bug  
C. Memory corruption  
D. Undefined behavior

Correct Answer: A  
Explanation: Implement backoff for transient failures.

**Q8.** Best practice for exception messages:
A. Hide context  
B. Include actionable context and error codes  
C. Use random strings  
D. Avoid logging

Correct Answer: B  
Explanation: Aid debugging and user communication.

**Q9.** Assertions differ from exceptions because:
A. They are used to test users  
B. They express programmer assumptions and may be disabled in release builds  
C. They always crash production  
D. They are purely compile-time

Correct Answer: B  
Explanation: Assert correctness assumptions.

**Q10.** A try-with-resources construct:
A. Only allocates memory  
B. Auto-closes resources on scope exit  
C. Parses grammars  
D. Prevents exceptions entirely

Correct Answer: B  
Explanation: Ensures deterministic resource cleanup.

**Q11.** The primary goal of exceptions is to:
A. Replace type systems  
B. Provide structured error signaling and recovery  
C. Improve parsing speed  
D. Eliminate runtime checks

Correct Answer: B  
Explanation: Communicate abnormal conditions without tangling normal control flow.

**Q12.** Stack unwinding refers to:
A. Inlining functions  
B. Popping frames until a handler is found  
C. Building SSA  
D. Allocating on the heap

Correct Answer: B  
Explanation: Unwinding searches for matching handlers.

**Q13.** Throwing from destructors during unwinding in C++:
A. Is safe and recommended  
B. Can call `std::terminate` if another exception is active  
C. Is ignored  
D. Disables RAII

Correct Answer: B  
Explanation: Double exceptions cause termination.

**Q14.** The strong exception guarantee ensures:
A. No exceptions occur  
B. Operation either completes or leaves state unchanged  
C. Cleanup may be skipped  
D. Performance is maximal

Correct Answer: B  
Explanation: Commit-or-rollback semantics.

**Q15.** In JavaScript, promise errors are handled via:
A. RAII  
B. `catch()` chains or `try { await } catch { }`  
C. Checked exceptions  
D. Signals

Correct Answer: B  
Explanation: Async errors propagate through promises and `await`.

**Q16.** Idempotent cleanup is important because:
A. Cleanup may run multiple times safely  
B. It speeds parsing  
C. It disables GC  
D. It removes types

Correct Answer: A  
Explanation: Robust under retries and cancellations.

**Q17.** Circuit breakers open when:
A. All requests succeed  
B. Error rate exceeds a threshold  
C. Program starts  
D. GC runs

Correct Answer: B  
Explanation: Avoids cascading failures by short-circuiting calls.

**Q18.** In .NET, deterministic cleanup is enabled by:
A. Macros  
B. `using` with `IDisposable`  
C. Finalizers only  
D. Attributes

Correct Answer: B  
Explanation: `Dispose()` runs at end of the `using` scope.

**Q19.** Sagas in distributed systems use:
A. Local ACID transactions only  
B. Compensation steps for long-running workflows  
C. Locks across services  
D. Shared memory

Correct Answer: B  
Explanation: Compensating actions undo partial progress.

**Q20.** Structured concurrency aims to:
A. Spawn detached tasks freely  
B. Tie task lifetimes to lexical scopes  
C. Disable cancellation  
D. Use only threads

Correct Answer: B  
Explanation: Predictable cancellation and error propagation.
