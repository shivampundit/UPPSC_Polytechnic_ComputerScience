
# Quick Revision Notes

## Compiler Basics
- Compiler: Translates high-level code to machine code.
- Interpreter: Executes code line by line without producing machine code.
- Assembler: Converts assembly code to machine code.

## Phases of Compilation
1. **Lexical Analysis:** Converts source code to tokens, removes whitespace/comments, uses regular expressions and DFA.
2. **Syntax Analysis:** Checks grammar using CFG, builds parse tree, detects syntax errors.
3. **Semantic Analysis:** Checks meaning, type compatibility, declarations, annotates syntax tree.
4. **Intermediate Code Generation:** Produces IR (e.g., TAC, quadruples) for portability and optimization.
5. **Code Optimization:** Improves IR for speed/memory (dead code elimination, constant folding, loop optimization).
6. **Code Generation:** Converts IR to target machine/assembly code, handles register allocation and instruction selection.
7. **Linking & Assembly:** Combines modules, resolves addresses, produces executable.

## Symbol Table
- Stores identifier info: name, type, scope, address, value.
- Implemented as hash table for fast lookup.

## Error Handling
- Types: Lexical, Syntax, Semantic, Logical (last not detected by compiler).
- Recovery: Panic mode (skip to synchronizing token), phrase-level (insert/replace symbols), error productions.

## Grammars & Parsing
- **BNF:** Notation for grammar rules.
- **CFG:** Used for syntax analysis, describes language structure.
- **Ambiguity:** Multiple parse trees for a string; must be avoided.
- **LL Parsing:** Top-down, leftmost derivation, recursive descent.
- **LR Parsing:** Bottom-up, rightmost derivation in reverse, handles more grammars.

## Syntax-Directed Translation
- Attaches semantic rules to grammar productions.
- **S-Attributed:** Only synthesized attributes.
- **L-Attributed:** Synthesized + inherited attributes (restricted form).
- Used for expression evaluation, type checking, code generation.

## Runtime Environment
- **Activation Record:** Stack frame for function calls (locals, return address, parameters).
- **Memory Allocation:** Static (compile-time), stack (function calls), heap (dynamic objects).
- **Scope:** Where variable is accessible; **Lifetime:** How long variable exists in memory.

## Code Optimization Techniques
- **Peephole Optimization:** Local improvements in small code windows.
- **Dead Code Elimination:** Removes code with no effect on output.
- **Constant Folding:** Computes constant expressions at compile time.
- **Loop Optimization:** Unrolling, invariant code motion, strength reduction.
- **Register Allocation:** Assigns variables to CPU registers for speed.

## Tools
- **YACC:** Generates parser from grammar.
- **LEX:** Generates lexical analyzer from regular expressions.

## Bootstrapping
- Writing a compiler in its own language; enables self-hosting and portability.

## Advanced Quick Notes
- **LLVM IR:** Common intermediate representation used across LLVM toolchain; enables language-agnostic optimizations.
- **SSA Form:** Each variable assigned once; simplifies data flow analysis and optimization.
- **JIT Compilation:** Runtime code generation (V8, HotSpot); balances compile speed with performance.
- **Parser Generators:** YACC/Bison (LALR), ANTLR (LL(*)), Flex/Lex (lexers).
- **Error Diagnostics:** Modern compilers provide rich error messages with fix suggestions.
- **Incremental Compilation:** Recompile only changed parts (language servers, IDEs).
- **LTO/PGO:** Link-time optimization and profile-guided optimization improve real-world performance.
- **Type Inference:** Hindley-Milner algorithm automatically deduces types.
- **Garbage Collection:** Automatic memory management (mark-sweep, copying, generational).
- **Calling Conventions:** Platform ABIs (cdecl, stdcall, fastcall) for parameter passing.

---
**Tip:** Use these notes for last-minute revision and to reinforce key concepts before exams.
