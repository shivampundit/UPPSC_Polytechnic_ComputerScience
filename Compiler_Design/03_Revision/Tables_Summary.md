
# Tables Summary

## 1. Phases of a Compiler
| Phase                  | Input                | Output               | Key Function                        |
|------------------------|----------------------|----------------------|-------------------------------------|
| Lexical Analysis       | Source code          | Tokens               | Tokenization, removes whitespace    |
| Syntax Analysis        | Tokens               | Parse tree           | Checks grammar, builds tree         |
| Semantic Analysis      | Parse tree           | Annotated tree       | Type checking, declarations         |
| Intermediate Code Gen. | Annotated tree       | IR code              | Platform-independent code           |
| Code Optimization      | IR code              | Optimized IR         | Improves speed/memory               |
| Code Generation        | Optimized IR         | Machine/assembly code| Final code for execution            |
| Linking & Assembly     | Object files         | Executable           | Combines modules, resolves addresses|

## 2. Types of Errors
| Error Type   | Detected By         | Example                        |
|-------------|---------------------|--------------------------------|
| Lexical     | Lexical Analyzer    | Invalid character              |
| Syntax      | Syntax Analyzer     | Missing semicolon              |
| Semantic    | Semantic Analyzer   | Type mismatch                  |
| Logical     | Not by compiler     | Incorrect algorithm            |

## 3. Memory Allocation Methods
| Method        | When Allocated   | Lifetime         | Example Use                |
|--------------|------------------|------------------|----------------------------|
| Static       | Compile time     | Entire program   | Global variables           |
| Stack        | Function call    | Call duration    | Local variables            |
| Heap         | Runtime          | Until freed      | Dynamic arrays/objects     |

## 4. Parsing Techniques Comparison
| Technique      | Approach    | Derivation      | Lookahead | Handles Left Recursion | Used In      |
|---------------|-------------|-----------------|-----------|-----------------------|--------------|
| LL(1)         | Top-down    | Leftmost        | 1         | No                    | Recursive Descent |
| LR(1)         | Bottom-up   | Rightmost (rev) | 1         | Yes                   | YACC, Bison  |
| SLR           | Bottom-up   | Rightmost (rev) | 1         | Yes                   | Simple LR     |
| LALR          | Bottom-up   | Rightmost (rev) | 1         | Yes                   | YACC, Bison  |

## 5. Code Optimization Techniques
| Technique                | Description                                 | Example                        |
|--------------------------|---------------------------------------------|--------------------------------|
| Peephole Optimization    | Local improvements in small code windows    | Replace inefficient sequence   |
| Dead Code Elimination    | Removes code with no effect on output       | Unused variable removal        |
| Constant Folding         | Computes constant expressions at compile    | 2+3 replaced by 5              |
| Loop Invariant Code Motion | Moves code outside loop if unchanged      | Pre-calculate outside loop     |
| Strength Reduction       | Replace expensive ops with cheaper ones     | x*2 replaced by x<<1           |

## 6. Symbol Table Entry Example
| Name   | Type   | Scope   | Address | Value |
|--------|--------|---------|---------|-------|
| x      | int    | local   | 1000    | 10    |
| sum    | float  | global  | 2000    | 0.0   |

---
**Tip:** Use these tables for quick comparison and memorization of key concepts.
