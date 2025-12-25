# Chapter 08: Exception Handling — MCQs

1) Exceptions are preferable when:
- A. Errors are part of normal return values
- B. Errors require unwinding and centralized handling
- C. Performance must be maximized at all costs
- D. Types are dynamic
- Answer: B — Structure error flow across call boundaries.

2) Checked vs unchecked exceptions mainly differ by:
- A. Runtime vs compile-time enforcement
- B. GC vs no GC
- C. Parsing style
- D. VM brand
- Answer: A — Checked must be declared/handled at compile time.

3) Finally blocks execute:
- A. Only when no exception
- B. On both normal completion and exceptions
- C. Never when exceptions occur
- D. Only on VM shutdown
- Answer: B — Guarantees cleanup.

4) Throwing exceptions for control flow:
- A. Is recommended for regular loops
- B. Is discouraged; exceptions should represent exceptional conditions
- C. Required in functional languages
- D. Required in logic languages
- Answer: B — Use for error conditions, not routine control.

5) Stack unwinding means:
- A. Expanding the heap
- B. Popping activation records to find a handler
- C. Parsing tokens
- D. Optimizing bytecode
- Answer: B — Search handlers while unwinding.

6) Resource acquisition is initialization (RAII) couples:
- A. Memory with parsing
- B. Resource lifetime with object lifetime for automatic cleanup
- C. Exceptions with coercion
- D. VM with IR
- Answer: B — Deterministic cleanup via destructors.

7) Retrying on exception is suitable when:
- A. Error is transient (e.g., I/O)
- B. Error is logical bug
- C. Memory corruption
- D. Undefined behavior
- Answer: A — Implement backoff for transient failures.

8) Best practice for exception messages:
- A. Hide context
- B. Include actionable context and error codes
- C. Use random strings
- D. Avoid logging
- Answer: B — Aid debugging and user communication.

9) Assertions differ from exceptions because:
- A. They are used to test users
- B. They express programmer assumptions and may be disabled in release builds
- C. They always crash production
- D. They are purely compile-time
- Answer: B — Assert correctness assumptions.

10) A try-with-resources construct:
- A. Only allocates memory
- B. Auto-closes resources on scope exit
- C. Parses grammars
- D. Prevents exceptions entirely
- Answer: B — Ensures deterministic resource cleanup.
