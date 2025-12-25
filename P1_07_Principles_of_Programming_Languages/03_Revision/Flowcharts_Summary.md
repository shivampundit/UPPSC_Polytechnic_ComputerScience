# Principles of Programming Languages — Flowcharts Summary

Compilation Pipeline
- Source → Lexing (tokens) → Parsing (AST) → Semantic Analysis (scopes/types) → IR → Optimization → Code Generation → Linking/Packaging.

Recursive-Descent Parsing (LL style)
- lookahead token → choose production → call function per nonterminal → match terminals → build AST nodes → return up the call stack.

Type Checking & Inference
- Build symbol table → enter scopes → attach types to identifiers → generate constraints → solve/infer → report type errors or proceed.

Exception Handling Flow
- Execute try block → if exception: search handlers (catch) up stack → run matching catch → always run finally/cleanup → continue or rethrow.

Closure Creation
- Define nested function → capture free variables from lexical scope → allocate closure object (code + environment) → invoke with captured bindings.

GC Mark-Sweep
- Root set discovery → mark reachable objects → sweep unmarked (reclaim) → optionally compact/defragment → resume program.

Deadlock Prevention
- Identify resources → impose total order → acquire in order → avoid hold-and-wait (pre-acquire or release before requesting next) → use timeouts/backoff.
