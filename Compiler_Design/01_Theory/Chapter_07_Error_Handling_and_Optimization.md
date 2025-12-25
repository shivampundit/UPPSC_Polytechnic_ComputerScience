
# Chapter 07: Error Handling and Optimization

## Error Detection and Recovery

Compilers must detect errors in source code and recover gracefully to continue processing. Errors can be:
- **Lexical Errors:** Invalid characters or tokens.
- **Syntax Errors:** Violations of grammar rules.
- **Semantic Errors:** Incorrect meaning, such as type mismatches.
- **Logical Errors:** Correct syntax and semantics, but incorrect program logic (not detected by compiler).

### Error Recovery Strategies
1. **Panic Mode Recovery:** Skip input symbols until a synchronizing token is found.
2. **Phrase-Level Recovery:** Replace or insert symbols to correct the error.
3. **Error Productions:** Add grammar rules to handle common errors.
4. **Global Correction:** Find the minimal changes needed to fix the input (rare in practice).

## Code Generation

Code generation is the process of translating intermediate representation (IR) into target machine code or assembly code.

### Steps in Code Generation
1. **Instruction Selection:** Choose appropriate machine instructions for each IR operation.
2. **Register Allocation:** Assign variables to machine registers for efficient access.
3. **Instruction Scheduling:** Arrange instructions to avoid pipeline stalls and improve performance.

## Code Optimization

Code optimization improves the intermediate or final code to make it run faster or use fewer resources.

### Types of Optimization
- **Peephole Optimization:** Localized improvements in small code sequences.
- **Loop Optimization:** Unrolling, invariant code motion, strength reduction.
- **Dead Code Elimination:** Remove code that does not affect program output.
- **Constant Folding:** Evaluate constant expressions at compile time.

## Summary Table

| Concept         | Description                                      |
|-----------------|--------------------------------------------------|
| Error Detection | Identifying errors in source code                |
| Error Recovery  | Strategies to continue after errors              |
| Code Generation | Translating IR to machine code                   |
| Optimization    | Improving code for speed and efficiency          |

---
**Key Points:**
- Error handling ensures robust compilation.
- Code generation and optimization are crucial for efficient executables.
