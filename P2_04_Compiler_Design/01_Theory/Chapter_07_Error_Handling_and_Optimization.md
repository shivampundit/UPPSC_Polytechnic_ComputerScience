# Chapter 7: Error Handling, Code Generation, and Optimization

## Error Detection and Recovery

### Error Types by Phase

| Phase | Error Type | Example |
|---|---|---|
| Lexical | Invalid character, malformed token | `@name`, `12.34.56` |
| Syntactic | Violation of grammar rules | Missing semicolon, unmatched parenthesis |
| Semantic | Type mismatch, undeclared variable | `int x = "hello"`, using undeclared `y` |
| Logical | Correct code with wrong meaning | Infinite loop, off-by-one |

### Error Recovery Strategies

| Strategy | Description | Speed | Quality |
|---|---|---|---|
| **Panic mode** | Discard tokens until a synchronizing token (`;`, `}`, keyword) is found | Fast | Poor — may skip large portions |
| **Phrase-level** | Replace erroneous prefix with a string that allows parsing to continue | Moderate | Better — local correction |
| **Error productions** | Add grammar productions that match known errors | Fast | Good for common errors |
| **Global correction** | Find minimum-edit-distance correction to input | Very slow | Optimal — theoretical interest |

### Panic Mode Recovery

```
Synchronizing tokens by context:
  Statement    → ;  }  end
  Expression   → )  ]  ;
  Declaration  → ;  }  type-keyword
  Block        → }  end

Algorithm:
  1. On error, pop stack until state with GOTO on error symbol
  2. Shift error symbol
  3. Discard input tokens until one is found that can follow error
```

### Phrase-Level Recovery

Common local corrections:
- Insert missing semicolon
- Delete extraneous comma
- Replace `:` with `;`
- Insert missing right parenthesis

---

## Code Generation

### Role in Compilation

```
  Source → [Front End] → IR → [Optimizer] → Optimized IR → [Code Generator] → Target Code
```

### Code Generator Requirements

| Requirement | Description |
|---|---|
| **Correctness** | Generated code must preserve source program semantics |
| **Efficiency** | Produce fast, compact target code |
| **Register usage** | Effective use of limited registers |
| **Instruction selection** | Choose best instructions for each IR construct |

### Target Code Forms

| Form | Description | Use |
|---|---|---|
| Absolute machine code | Fixed memory addresses | Simple systems, JIT |
| Relocatable object code | Symbols resolved by linker | Separate compilation |
| Assembly code | Symbolic instructions | Debugging, portability |

---

### Instruction Selection

Simple treewalk translation vs. optimal selection:

For `x = y + z` (all in memory):

**Naive code (3-address → 1 instruction per TAC):**
```
MOV y, R0
ADD z, R0
MOV R0, x
```

**If machine supports memory operands:**
```
MOV y, x
ADD z, x         (2 instructions instead of 3)
```

### Register Allocation

Register allocation decides which values reside in registers vs. memory.

| Approach | Description |
|---|---|
| **Local (basic block)** | Allocate registers within a single basic block |
| **Global** | Allocate across basic blocks using interference graphs |
| **Graph coloring** | Build interference graph, color with $k$ colors (= $k$ registers) |
| **Linear scan** | Simpler $O(n)$ algorithm used in JIT compilers |

**Graph Coloring Method:**
1. Build interference graph: node = live range, edge = two ranges live simultaneously
2. Attempt to color with $k$ colors ($k$ = number of registers)
3. If coloring fails, **spill** a variable to memory
4. NP-complete in general; heuristics used (Chaitin's algorithm)

### Basic Block and Flow Graph

**Basic block:** Maximal sequence of consecutive instructions with:
- No branches in (except entry)
- No branches out (except exit)

**Flow graph construction:**
1. Identify leaders:
   - First instruction
   - Target of any jump
   - Instruction following any jump
2. Each leader starts a basic block (ends before next leader)
3. Add edges for control flow between blocks

```
Block B1: t1 = a + b       B1 ──→ B2
          t2 = t1 * c           │
          if t2 > 100           ↓
            goto B3         B2 ──→ B3
                                │
Block B2: t3 = a - b           ↓
          goto B4           B3 ──→ B4

Block B3: t3 = t2 + 1          ↓
          goto B4           B4 (exit)

Block B4: x = t3
```

---

## Code Optimization

### Classification

| Dimension | Categories |
|---|---|
| **Scope** | Local (within basic block), Global (across blocks within function), Interprocedural (across functions) |
| **Dependence** | Machine-independent (on IR), Machine-dependent (on target) |
| **Effect** | Speed improvement, Size reduction, Power reduction |

---

### Local Optimizations (Within Basic Blocks)

| Technique | Before | After |
|---|---|---|
| **Constant folding** | `x = 3 + 5` | `x = 8` |
| **Constant propagation** | `x = 5; y = x + 3` | `x = 5; y = 8` |
| **Algebraic simplification** | `x = y * 1`, `x = y + 0` | `x = y` |
| **Strength reduction** | `x = y * 2` | `x = y << 1` |
| **Dead code elimination** | `x = 5` (x never used) | (removed) |
| **Common subexpression elimination** | `a = b+c; d = b+c` | `t = b+c; a = t; d = t` |
| **Copy propagation** | `x = y; z = x + 1` | `z = y + 1` |

### DAG for Basic Block Optimization

Directed Acyclic Graph identifies common subexpressions within a basic block.

For: `a = b + c; d = b + c; e = a + d`

```
         [e]
          |
         [+]
        /   \
      [a]   [d]      ← a and d share the same computation
        \   /
         [+]          ← common subexpression b+c
        /   \
      [b]   [c]
```

Optimized: `t = b + c; a = t; d = t; e = a + d`

---

### Loop Optimizations

| Technique | Description | Example |
|---|---|---|
| **Code motion (loop-invariant)** | Move computations that don't change in the loop to before the loop | `x = y * z` inside loop → move before loop |
| **Induction variable elimination** | Replace derived induction variables with simpler computations | Replace `j = 4*i` with `j += 4` |
| **Loop unrolling** | Duplicate loop body to reduce branch overhead | Unroll by factor 4 |
| **Loop fusion** | Combine adjacent loops with same bounds | Two `for i` loops → one |
| **Loop interchange** | Swap nested loop order for better cache behavior | Row-major access pattern |

### Loop-Invariant Code Motion Example

```
Before:                      After:
                             t1 = limit - 2
for (i=0; i<n; i++) {       for (i=0; i<n; i++) {
  x = y + z;                  a[i] = t1 * i;
  a[i] = (limit - 2) * i;   }
}
```

### Induction Variable Elimination

```
Before:                      After:
for (i=0; i<n; i++) {       t = &a[0]
  a[i] = 0;                 t_end = &a[n]
}                            while (t < t_end) {
                               *t = 0;
                               t++;
  address = base + i*4       }
  → replaced with t += 4
```

---

### Global (Interprocedural Block) Optimizations

#### Data Flow Analysis Framework

| Analysis | Direction | Meet Operator | Transfer Function | Computes |
|---|---|---|---|---|
| **Reaching definitions** | Forward | Union (∪) | $out[B] = gen[B] \cup (in[B] - kill[B])$ | Which definitions reach each point |
| **Live variables** | Backward | Union (∪) | $in[B] = use[B] \cup (out[B] - def[B])$ | Which variables are live |
| **Available expressions** | Forward | Intersection (∩) | $out[B] = e\_gen[B] \cup (in[B] - e\_kill[B])$ | Which expressions need not be recomputed |
| **Very busy expressions** | Backward | Intersection (∩) | $in[B] = use[B] \cup (out[B] - def[B])$ | Expressions computed on all paths |

#### Iterative Algorithm Pattern

```
Initialize out[B] for all blocks
repeat
    for each block B:
        in[B] = meet over all predecessors' out
        out[B] = transfer(in[B])
until no changes (fixed point)
```

---

### Peephole Optimization

Examines a sliding window (peephole) of consecutive instructions:

| Pattern | Replacement |
|---|---|
| `MOV R0, x; MOV x, R0` | `MOV R0, x` (redundant load) |
| `JUMP L1; L1: JUMP L2` | `JUMP L2` (jump chaining) |
| `JUMP L1; <dead code>; L1:` | `JUMP L1; L1:` (unreachable code removal) |
| `ADD R0, #0` | (removed — identity operation) |
| `MUL R0, #2` | `SHL R0, #1` (strength reduction) |

---

## Optimization Summary

```
Optimization Levels (GCC-style):

  -O0: No optimization (fast compilation, easy debugging)
  -O1: Basic optimizations (constant folding, dead code)
  -O2: Standard optimizations (CSE, code motion, register allocation)
  -O3: Aggressive (loop unrolling, function inlining, vectorization)
  -Os: Optimize for size
```

| Optimization | Scope | Typical Speedup |
|---|---|---|
| Register allocation | Global | 10–30% |
| Common subexpression elimination | Local/Global | 5–15% |
| Loop-invariant code motion | Loop | 5–20% |
| Induction variable elimination | Loop | 5–15% |
| Inlining | Interprocedural | 10–25% |
| Dead code elimination | Local/Global | Variable |
| Peephole | Local | 2–5% |
