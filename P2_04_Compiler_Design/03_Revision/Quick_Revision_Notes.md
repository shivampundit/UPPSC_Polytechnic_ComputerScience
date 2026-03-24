# Quick Revision Notes: Compiler Design

## 1. Compiler Phases & Passes

### Compiler Structure
```
Source Code → Lexical Analyzer → Syntax Analyzer → Semantic Analyzer →
Intermediate Code Generator → Code Optimizer → Code Generator → Target Code
```

### Phases Overview
| Phase | Input | Output | Errors Detected |
|-------|-------|--------|-----------------|
| **Lexical Analysis** | Character stream | Token stream | Illegal characters, malformed tokens |
| **Syntax Analysis** | Token stream | Parse tree/AST | Missing semicolons, unmatched braces |
| **Semantic Analysis** | Parse tree | Annotated tree | Type mismatches, undeclared variables |
| **Intermediate Code** | Annotated tree | IR (3-address code) | N/A |
| **Code Optimization** | IR | Optimized IR | N/A |
| **Code Generation** | Optimized IR | Target code | N/A |

### Symbol Table
- **Stores:** Identifiers, types, scope, memory location
- **Operations:** Insert, lookup, delete (on scope exit)
- **Data Structures:** Hash table (fast O(1) average), Binary search tree (ordered)
- **Used by:** All phases (populated during lexical/syntax, queried during semantic/code gen)

### Passes
- **Single Pass:** One scan through source (fast, limited optimization)
- **Multi Pass:** Multiple scans (more optimization, slower)
- **Two Pass:** Common (syntax/semantic in pass 1, code gen in pass 2)

### Bootstrapping
- **Problem:** Write compiler for language L in language L itself
- **Solution:** T-diagram approach
  1. Write compiler in another language (C)
  2. Use it to compile minimal L compiler
  3. Use minimal compiler to compile full L compiler

---

## 2. Lexical Analysis

### Token Types
| Type | Examples | Pattern |
|------|----------|---------|
| **Keywords** | if, while, return | Reserved words |
| **Identifiers** | x, count, _temp | Letter followed by letters/digits |
| **Literals** | 123, 3.14, "hello" | Number/string patterns |
| **Operators** | +, -, *, ==, <= | Operator symbols |
| **Punctuation** | ;, (, ), {, } | Delimiters |

### Regular Expressions
- **Operations:** Alternation (|), Concatenation, Kleene star (*)
- **Examples:**
  - Identifier: `[a-zA-Z][a-zA-Z0-9_]*`
  - Integer: `[0-9]+`
  - Float: `[0-9]+\.[0-9]+`

### Finite Automata
- **NFA (Non-deterministic):** Multiple transitions for same input, ε-transitions
- **DFA (Deterministic):** Single transition per input, no ε-transitions
- **Conversion:** RE → NFA (Thompson's) → DFA (Subset Construction) → Minimized DFA

### DFA Minimization
1. **Partition states:** Accepting vs non-accepting
2. **Refine partitions:** Split if transitions go to different partitions
3. **Repeat** until no more splits
4. **Merge states** in same partition

### Lexical Error Recovery
- **Delete:** Skip unexpected character
- **Insert:** Insert missing character
- **Replace:** Replace incorrect character
- **Transpose:** Swap adjacent characters

---

## 3. Syntax Analysis (Parsing)

### Context-Free Grammar (CFG)
- **4-tuple:** $(V, T, P, S)$
  - $V$ = Variables (non-terminals)
  - $T$ = Terminals
  - $P$ = Productions (rules)
  - $S$ = Start symbol

### Derivations
- **Leftmost:** Always expand leftmost non-terminal first
- **Rightmost:** Always expand rightmost non-terminal first
- **Parse Tree:** Graphical representation of derivation

### Ambiguity
- **Ambiguous grammar:** Multiple parse trees for same sentence
- **Example:** $E \to E + E \mid E * E \mid \text{id}$
  - String $\text{id} + \text{id} * \text{id}$ has 2 parse trees
- **Resolution:**
  - Rewrite grammar (precedence, associativity)
  - Use disambiguation rules (yacc %left, %right)

### Top-Down Parsing

#### Recursive Descent
- **Recursive functions** for each non-terminal
- **Backtracking** if wrong production chosen
- **Limitations:** Left recursion, backtracking expensive

#### Predictive Parsing (LL(1))
- **No backtracking** (use lookahead)
- **FIRST($\alpha$):** Set of terminals that can begin $\alpha$
- **FOLLOW($A$):** Set of terminals that can follow $A$
- **Parsing Table:** $M[A, a]$ = production to use for non-terminal $A$ and terminal $a$

**Building LL(1) Table:**
1. For production $A \to \alpha$:
   - For each terminal $a$ in FIRST($\alpha$): $M[A, a] = A \to \alpha$
   - If ε in FIRST($\alpha$): For each terminal $b$ in FOLLOW($A$): $M[A, b] = A \to \alpha$

**Limitations:**
- Cannot handle left recursion
- Cannot handle left factoring needed

### Bottom-Up Parsing

#### LR Parsing
- **Shift-Reduce:** Shift terminals onto stack, reduce when handle found
- **LR(0):** No lookahead
- **SLR (Simple LR):** Use FOLLOW for reduce decisions
- **LR(1):** 1-symbol lookahead (most powerful, large tables)
- **LALR:** Merge LR(1) states (smaller tables, used by yacc)

**LR Parser Actions:**
1. **Shift:** Push next input symbol onto stack
2. **Reduce:** Pop handle from stack, push LHS non-terminal
3. **Accept:** Parsing successful
4. **Error:** Syntax error

**Conflicts:**
- **Shift-Reduce:** Don't know whether to shift or reduce
- **Reduce-Reduce:** Multiple reduce choices

---

## 4. Semantic Analysis & Type Checking

### Syntax-Directed Translation (SDT)
- **Attributes:** Values associated with grammar symbols
- **Semantic Rules:** Compute attribute values

### Attribute Types
| Type | Direction | Example |
|------|-----------|---------|
| **Synthesized** | Bottom-up (from children) | Expression value |
| **Inherited** | Top-down (from parent/siblings) | Type information |

### Attribute Grammars
- **S-attributed:** Only synthesized attributes (bottom-up)
- **L-attributed:** Synthesized + inherited (left-to-right)

### Type Checking
- **Type Expressions:** Basic types, arrays, pointers, functions
- **Type Equivalence:**
  - **Structural:** Same structure (C)
  - **Name:** Same type name (Pascal)
- **Type Coercion:** Implicit type conversion (int → float)

### Type Checking Rules
```
E1 → E2 + E3:  if E2.type = int and E3.type = int
               then E1.type = int

E1 → E2 + E3:  if E2.type = float or E3.type = float
               then E1.type = float (coercion)
```

---

## 5. Intermediate Representation

### Three-Address Code
**Form:** $x = y \text{ op } z$ (at most one operator per statement)

**Types:**
1. **Assignment:** $x = y \text{ op } z$
2. **Copy:** $x = y$
3. **Conditional Jump:** if $x$ relop $y$ goto $L$
4. **Unconditional Jump:** goto $L$
5. **Function Call:** $x = \text{call } p, n$
6. **Return:** return $y$

### Representations

#### Quadruples (4 fields)
| op | arg1 | arg2 | result |
|----|------|------|--------|
| + | a | b | t1 |
| * | t1 | c | t2 |

**Pros:** Easy to rearrange
**Cons:** Need temporary names

#### Triples (3 fields)
| op | arg1 | arg2 |
|----|------|------|
| + | a | b |
| * | (1) | c |

**Pros:** No temporary names (use instruction numbers)
**Cons:** Hard to rearrange (instruction numbers change)

### Control Flow Translation

#### If-Then-Else
```
E.true = new label
E.false = new label
after = new label

Code for E with jumps to E.true or E.false
E.true: Code for S1
        goto after
E.false: Code for S2
after:  ...
```

#### While Loop
```
begin = new label
E.true = new label
E.false = new label

begin:  Code for E
E.true: Code for S
        goto begin
E.false: ...
```

### Backpatching
- **Problem:** Don't know target label when generating jump
- **Solution:** Generate jump with empty target, fill in later
- **Implementation:** Maintain lists of incomplete jumps, patch when target known

---

## 6. Symbol Tables & Runtime Environment

### Symbol Table Organization
| Method | Lookup | Insert | Best For |
|--------|--------|--------|----------|
| **Linked List** | O(n) | O(1) | Small programs |
| **Binary Search Tree** | O(log n) | O(log n) | Ordered access |
| **Hash Table** | O(1) avg | O(1) avg | Large programs |

### Scope Management
- **Lexical Scope:** Scope determined by program text
- **Dynamic Scope:** Scope determined by call sequence (rare)
- **Implementation:** Symbol table stack (push on scope entry, pop on exit)

### Runtime Memory Layout
```
High Address
┌──────────────┐
│ Command Args │
├──────────────┤
│    Stack     │ ← Grows downward (local vars, params)
│      ↓       │
│              │
│      ↑       │
│     Heap     │ ← Grows upward (dynamic allocation)
├──────────────┤
│ Static Data  │ (global vars, constants)
├──────────────┤
│  Code/Text   │ (program instructions)
└──────────────┘
Low Address
```

### Activation Record (Stack Frame)
```
┌─────────────────┐
│ Return Address  │
├─────────────────┤
│ Previous FP     │ (dynamic link)
├─────────────────┤
│ Parameters      │
├─────────────────┤
│ Local Variables │
├─────────────────┤
│ Temporaries     │
├─────────────────┤
│ Saved Registers │
└─────────────────┘
```

### Parameter Passing
| Method | Mechanism | Use |
|--------|-----------|-----|
| **Call-by-Value** | Copy value | Default (C, Java) |
| **Call-by-Reference** | Pass address | Modify caller's variable (C++ &) |
| **Call-by-Name** | Substitute expression | Lazy evaluation (Haskell) |
| **Call-by-Value-Result** | Copy in/out | Concurrent programs |

---

## 7. Code Optimization

### Types of Optimization
| Level | Scope | Examples |
|-------|-------|----------|
| **Local** | Basic block | Constant folding, algebraic simplification |
| **Global** | Entire function | Common subexpression elimination, loop optimization |
| **Interprocedural** | Multiple functions | Inlining, constant propagation |

### Basic Blocks
- **Definition:** Sequence of instructions with single entry (first) and single exit (last)
- **Leaders:** First instruction, target of jump, instruction after jump
- **Construction:** Split at leaders

### Data Flow Analysis
| Analysis | Direction | Goal | Formula |
|----------|-----------|------|---------|
| **Reaching Definitions** | Forward | Which definitions reach a point? | $\text{out}[B] = \text{gen}[B] \cup (\text{in}[B] - \text{kill}[B])$ |
| **Live Variables** | Backward | Which variables used later? | $\text{in}[B] = \text{use}[B] \cup (\text{out}[B] - \text{def}[B])$ |
| **Available Expressions** | Forward | Which expressions already computed? | $\text{out}[B] = \text{gen}[B] \cup (\text{in}[B] - \text{kill}[B])$ |

### Local Optimizations
1. **Constant Folding:** $x = 3 + 5 \to x = 8$
2. **Constant Propagation:** $x = 5; y = x + 3 \to y = 8$
3. **Copy Propagation:** $x = y; z = x \to z = y$
4. **Dead Code Elimination:** Remove unused code
5. **Algebraic Simplification:** $x * 1 \to x$, $x + 0 \to x$
6. **Strength Reduction:** $x * 2 \to x << 1$
7. **Common Subexpression Elimination (CSE):** 
   ```
   t1 = a + b
   t2 = a + b  →  t2 = t1
   ```

### Loop Optimizations
1. **Code Motion:** Move loop-invariant code outside loop
   ```
   for (i = 0; i < n; i++)
       x = a + b;  →  x = a + b;
                       for (i = 0; i < n; i++) ...
   ```
2. **Induction Variable Elimination:** Replace with simpler variable
3. **Loop Unrolling:** Replicate loop body (reduce overhead)
4. **Loop Fusion:** Combine adjacent loops (better cache locality)
5. **Loop Interchange:** Change loop order (better cache access)

### Register Allocation
- **Problem:** Assign variables to limited registers
- **Graph Coloring:** Build interference graph, color with k colors (k = # registers)
- **Spilling:** If can't color, store some variables in memory

---

## 8. Code Generation

### Target Code Requirements
1. **Correctness:** Preserve semantics
2. **Efficiency:** Fast execution, small size
3. **Debuggability:** Support debugging (line numbers, variable names)

### Instruction Selection
- **Tiling:** Cover IR with machine instruction patterns
- **Tree Pattern Matching:** Dynamic programming for optimal tiling
- **Example:**
  ```
  t1 = a + b    →    ADD R1, a, b
  t2 = t1 * c   →    MUL R2, R1, c
  ```

### Register Allocation
- **Goal:** Minimize memory access
- **Live Range:** Interval where variable is live
- **Linear Scan Algorithm:** Efficient approximation
- **Graph Coloring:** Optimal but expensive

### Peephole Optimization
- **Sliding window** over generated code
- **Patterns:**
  1. **Redundant Load/Store:** `LOAD R1, x; STORE R1, x` → `LOAD R1, x`
  2. **Jump to Jump:** `goto L1; L1: goto L2` → `goto L2`
  3. **Unreachable Code:** After unconditional jump
  4. **Strength Reduction:** Expensive ops → cheaper ops

---

## 9. Error Handling

### Error Types by Phase
| Phase | Error Type | Example |
|-------|------------|---------|
| **Lexical** | Illegal character | `@` in identifier |
| **Syntax** | Missing delimiter | Unmatched `{` |
| **Semantic** | Type mismatch | `int x = "hello";` |
| **Runtime** | Division by zero | `x / 0` |

### Error Recovery Strategies
| Strategy | Description | Pros | Cons |
|----------|-------------|------|------|
| **Panic Mode** | Skip until synchronizing token (;) | Simple, fast | May skip too much |
| **Phrase-Level** | Local corrections (insert/delete token) | Better recovery | May loop |
| **Error Productions** | Add error-handling productions to grammar | Precise | Grammar complexity |
| **Global Correction** | Minimal changes to parse | Optimal | Expensive |

### Error Reporting
- **Line number, column number**
- **Error message:** Clear, actionable
- **Context:** Show surrounding code
- **Suggestions:** Possible fixes

---

## Quick Reference Tables

### Parsing Method Comparison
| Method | Type | Lookahead | Grammar Class | Power |
|--------|------|-----------|---------------|-------|
| **Recursive Descent** | Top-down | k | LL(k) | Weak |
| **LL(1)** | Top-down | 1 | LL(1) | Moderate |
| **SLR** | Bottom-up | 1 | SLR | Good |
| **LR(1)** | Bottom-up | 1 | LR(1) | Powerful |
| **LALR** | Bottom-up | 1 | LALR | Good (practical) |

### Optimization Levels (GCC-style)
| Level | Optimizations | Use Case |
|-------|---------------|----------|
| **-O0** | None | Debugging |
| **-O1** | Basic (local) | Development |
| **-O2** | Standard (global, loop) | Production |
| **-O3** | Aggressive (inlining, vectorization) | Performance-critical |
| **-Os** | Size optimization | Embedded systems |

---

## Important Algorithms

### FIRST and FOLLOW
```
FIRST(X):
  if X is terminal: {X}
  if X → ε: {ε}
  if X → Y1Y2...Yk: FIRST(Y1) ∪ FIRST(Y2) ∪ ... (skip if Yi ⇒* ε)

FOLLOW(S): {$}  ($ = end marker)
FOLLOW(A):
  if A → αBβ: FIRST(β) - {ε} ∪ FOLLOW(A) (if ε ∈ FIRST(β))
  if A → αB: FOLLOW(A)
```

### LR(0) States
1. **Add** $S' \to \cdot S$ to state 0
2. **Closure:** If $A \to \alpha \cdot B\beta$, add all $B \to \cdot \gamma$
3. **Goto:** Move dot over symbol, create new state
4. **Repeat** until no new states

---

## Exam Tips
- ✅ **Phases:** Know input/output and errors for each phase
- ✅ **Regular Expressions:** Convert RE → NFA → DFA, minimize DFA
- ✅ **Parsing:** Calculate FIRST/FOLLOW, build LL(1) table, identify conflicts
- ✅ **Ambiguity:** Detect ambiguous grammars, resolve with precedence/associativity
- ✅ **Three-Address Code:** Convert high-level code to quadruples/triples
- ✅ **Activation Records:** Draw stack frame layout, parameter passing mechanisms
- ✅ **Optimization:** Identify optimization opportunities, apply transformations
- ✅ **Register Allocation:** Build interference graph, graph coloring
- ✅ **Error Recovery:** Choose appropriate strategy for different error types

---

**Key Takeaway:** Compiler = **Analysis (Front-End) + Synthesis (Back-End)**
- Analysis: Lexical → Syntax → Semantic (understand source)
- Synthesis: IR Generation → Optimization → Code Generation (produce target)
- Symbol Table & Error Handling: Used throughout
