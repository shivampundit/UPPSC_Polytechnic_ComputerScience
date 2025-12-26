
# At a Glance

## Quick Key Tips for Compiler Design Exam Prep

- **Compiler:** Translates high-level language to machine code.
- **Phases:** Lexical → Syntax → Semantic → IR Generation → Optimization → Code Generation → Linking.
- **Lexical Analysis:** Converts code to tokens using regular expressions and DFA.
- **Syntax Analysis:** Builds parse tree using CFGs; detects grammatical errors.
- **Semantic Analysis:** Checks meaning, type compatibility, and declarations.
- **Intermediate Code:** Platform-independent, bridges source and target code.
- **Optimization:** Improves code efficiency (speed, memory).
- **Code Generation:** Produces machine/assembly code from IR.
- **Symbol Table:** Stores identifier info (name, type, scope, address).
- **Error Handling:** Detects and recovers from lexical, syntax, semantic errors.
- **Bootstrapping:** Writing a compiler in its own language.
- **Single vs Multi-pass:** Single-pass is faster, multi-pass allows more analysis.
- **FSM:** Used in lexical analysis for pattern recognition.
- **BNF:** Notation for writing grammar rules.
- **Ambiguity:** Grammar with multiple parse trees for a string.
- **LL vs LR Parsing:** LL is top-down, LR is bottom-up.
- **S-Attributed:** Only synthesized attributes; L-Attributed: synthesized + inherited.
- **Activation Record:** Stack frame for function calls (locals, return address).
- **Static vs Stack vs Heap Allocation:** Static (compile-time), Stack (function calls), Heap (dynamic).
- **Peephole Optimization:** Local code improvement in small instruction windows.
- **Dead Code Elimination:** Removes code with no effect on output.
- **Constant Folding:** Computes constant expressions at compile time.
- **Loop Optimization:** Unrolling, invariant code motion for faster loops.
- **Register Allocation:** Assigns variables to CPU registers for speed.
- **Panic Mode Recovery:** Skips input until synchronizing token after error.
- **Phrase-level Recovery:** Replaces/inserts symbols to correct errors.
- **YACC:** Tool for generating parsers from grammar.
- **Parse Tree:** Hierarchical structure of parsed input.
- **IR (Intermediate Representation):** Easier to optimize and translate.
- **Global vs Local Optimization:** Global considers whole program, local is within basic blocks.

## Modern Compiler Essentials
- **LLVM:** Modular infrastructure; separates front-end, optimizer, back-end.
- **SSA Form:** Variables assigned once; powerful for optimizations.
- **CFG:** Control Flow Graph represents program flow; used in optimization.
- **AST vs Parse Tree:** AST is simplified, omits syntactic sugar.
- **GLR:** Generalized LR handles ambiguous grammars with multiple parse stacks.
- **Packrat Parsing:** Memoization-based, linear time for PEGs.
- **Incremental Parsing:** Update parse tree as code changes (IDEs).
- **Closures:** Capture lexical environment; require heap allocation.
- **Tail Call Optimization:** Reuse activation records for recursion.
- **LTO:** Link-Time Optimization across compilation units.
- **PGO:** Profile-Guided Optimization uses runtime data.
- **Sanitizers:** AddressSanitizer, ThreadSanitizer detect bugs at runtime.

---
**Tip:** Review these points before the exam for a quick and effective revision.
