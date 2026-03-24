# Chapter 1: Introduction — Phases and Passes

## What Is a Compiler?

A compiler translates a program written in a **source language** into an equivalent program in a **target language**, reporting errors detected during translation.

```
Source Program → [Compiler] → Target Program
                     │
                Error Messages
```

### Compiler vs. Interpreter

| Feature | Compiler | Interpreter |
|---|---|---|
| Translation | Entire program before execution | Statement by statement |
| Output | Executable program | Immediate execution results |
| Speed of execution | Fast (pre-compiled) | Slow (runtime translation overhead) |
| Error reporting | All errors at compile time | Stops at first runtime error |
| Memory | Requires separate target program | No separate target program |
| Examples | GCC, javac | CPython, Ruby MRI |

---

## Phases of a Compiler

```
Source Program
     │
     ▼
┌─────────────────┐
│ Lexical Analysis │ ──→ Token Stream
│   (Scanner)      │
└────────┬────────┘
         ▼
┌─────────────────┐
│ Syntax Analysis  │ ──→ Parse Tree / AST
│   (Parser)       │
└────────┬────────┘
         ▼
┌─────────────────┐
│Semantic Analysis │ ──→ Annotated AST
│ (Type Checking)  │
└────────┬────────┘
         ▼
┌─────────────────┐
│ Intermediate Code│ ──→ Three-Address Code / IR
│  Generation      │
└────────┬────────┘
         ▼
┌─────────────────┐
│ Code Optimization│ ──→ Optimized IR
│                  │
└────────┬────────┘
         ▼
┌─────────────────┐
│ Code Generation  │ ──→ Target Machine Code
│                  │
└─────────────────┘

Throughout all phases:
├── Symbol Table Manager
└── Error Handler
```

### Phase Summary

| Phase | Input | Output | Key Task |
|---|---|---|---|
| **Lexical Analysis** | Character stream | Token stream | Group characters into tokens (keywords, identifiers, literals) |
| **Syntax Analysis** | Token stream | Parse tree/AST | Check grammatical structure using CFG |
| **Semantic Analysis** | Parse tree | Annotated tree | Type checking, scope resolution, semantic rules |
| **Intermediate Code Gen** | Annotated tree | IR (three-address code) | Machine-independent representation |
| **Code Optimization** | IR | Optimized IR | Improve speed/size without changing meaning |
| **Code Generation** | Optimized IR | Target code | Register allocation, instruction selection |

### Worked Example

Source: `position = initial + rate * 60`

| Phase | Output |
|---|---|
| Lexer | `<id,1> <=> <id,2> <+> <id,3> <*> <num,60>` |
| Parser | Parse tree with precedence: `*` before `+` |
| Semantic | Type checking: `rate` is float → coerce `60` to `60.0` |
| IR Gen | `t1 = inttofloat(60)` → `t2 = rate * t1` → `t3 = initial + t2` → `position = t3` |
| Optimizer | `t1 = rate * 60.0` → `position = initial + t1` |
| Code Gen | `LDF R1, rate` → `MULF R1, #60.0` → `LDF R2, initial` → `ADDF R1, R2` → `STF position, R1` |

---

## Passes

A **pass** reads the source (or intermediate representation) completely once.

| Aspect | Single-Pass | Multi-Pass |
|---|---|---|
| Speed | Faster (one read) | Slower (multiple reads) |
| Memory | Lower | Higher (or uses temp files) |
| Optimization | Limited | Better (more information available) |
| Language constraint | Requires forward declarations | No forward-declaration requirement |
| Examples | Pascal, C (mostly) | Java, modern optimizing compilers |

Many compilers combine multiple phases into a single pass (e.g., lexer + parser + IR gen in one pass).

---

## Bootstrapping

Using a compiler to compile itself. Technique for porting compilers to new platforms.

### T-Diagram Representation

```
┌────────────────┐
│    S → T       │    Compiler from source S to target T
│      I         │    implemented in language I
└────────────────┘
```

### Bootstrapping Steps (new language L on machine M)

1. Write a simple compiler for a subset of L in existing language (e.g., C)
2. Write a full compiler for L **in L itself** (self-hosting)
3. Compile the self-hosting compiler using the simple compiler
4. The output is a full compiler for L running on M

```
Step 1: [L_subset → M in C] → compile with GCC → [L_subset → M in M]
Step 2: Write [L → M in L]
Step 3: Compile [L → M in L] using [L_subset → M in M] → [L → M in M]
Step 4: Recompile [L → M in L] using [L → M in M] → Full [L → M in M]
```

### Cross-Compilation

Compile for a target machine different from the host machine. Common in embedded systems development.

---

## Compiler Construction Tools

| Tool | Purpose | Example |
|---|---|---|
| **Scanner generator** | Generates lexer from regex specifications | Lex, Flex |
| **Parser generator** | Generates parser from grammar | Yacc, Bison, ANTLR |
| **Syntax-directed translation** | Attached semantic actions to grammar | Yacc actions, attribute grammars |
| **Code generator** | Automatic instruction selection | BURG, IBURG |
| **Data-flow analysis** | Optimization framework | Used internally in GCC, LLVM |

### Lex and Yacc Workflow

```
Lex spec (.l) → [Lex] → lex.yy.c ─────────┐
                                              ├──→ [C Compiler] → Executable
Yacc spec (.y) → [Yacc] → y.tab.c ──────────┘
```
