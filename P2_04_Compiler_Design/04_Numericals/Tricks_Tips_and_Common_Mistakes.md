
# Tricks, Tips and Common Mistakes

## Tricks & Tips
- Always check the type and scope of variables in symbol table questions.
- For regular expressions, remember that `*` means zero or more, `+` means one or more.
- In DFA/NFA problems, draw the state diagram step by step for clarity.
- For parsing questions, write out the derivation or parse tree to avoid ambiguity.
- In code optimization, look for redundant operations (e.g., `x*1`, `x+0`, dead code).
- Use mnemonic devices for remembering compiler phases (e.g., "LSSICOL" for Lexical, Syntax, Semantic, Intermediate, Code Optimization, Code Generation, Linking).
- For error recovery, know the difference between panic mode (skip to synchronizing token) and phrase-level (insert/replace symbols).
- In numerical problems, always write units (seconds, bytes, etc.) in your answer.
- For operator precedence, memorize the standard table (e.g., `*`/`/` > `+`/`-` > `=`).
- When converting regular expressions to automata, break down the expression into smaller parts.

## Common Mistakes
- Confusing tokens (output of lexer) with lexemes (actual character sequence).
- Forgetting to check for ambiguity in grammar questions.
- Mixing up top-down (LL) and bottom-up (LR) parsing techniques.
- Ignoring inherited attributes in L-attributed definitions.
- Overlooking the need for error handling in each compiler phase.
- Not optimizing code fully (missing dead code or constant folding opportunities).
- Miscalculating stack space in recursive function problems.
- Forgetting to update the symbol table after variable assignment or scope change.
- Using incorrect regular expression syntax (e.g., missing brackets or quantifiers).
- Not drawing diagrams or flowcharts when required in the exam (they fetch easy marks).

---
**Tip:** Review these points before the exam to avoid common pitfalls and maximize your score.
