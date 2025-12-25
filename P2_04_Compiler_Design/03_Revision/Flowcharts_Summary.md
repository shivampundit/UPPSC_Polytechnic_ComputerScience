
# Flowcharts Summary

## 1. Compilation Process Flowchart
**Description:**
Shows the sequence: Source Code → Lexical Analysis → Syntax Analysis → Semantic Analysis → Intermediate Code Generation → Code Optimization → Code Generation → Linking & Assembly → Executable.
**Steps:**
1. Start with source code.
2. Each phase processes input and passes output to the next.
3. Error handling and symbol table access at each phase.
4. Ends with executable code.

## 2. Lexical Analysis Flowchart
**Description:**
Depicts the process of reading characters, grouping into tokens, skipping whitespace/comments, and handling errors.
**Steps:**
1. Read next character.
2. If whitespace/comment, skip.
3. If valid token pattern, generate token.
4. If invalid, report lexical error.
5. Repeat until end of input.

## 3. Syntax Analysis (Parsing) Flowchart
**Description:**
Shows token stream input, parse tree construction, error detection, and recovery.
**Steps:**
1. Receive tokens from lexer.
2. Apply grammar rules to build parse tree.
3. If rule not matched, report syntax error.
4. Attempt error recovery.
5. Continue until all tokens processed.

## 4. Semantic Analysis Flowchart
**Description:**
Checks for type compatibility, undeclared variables, and semantic errors.
**Steps:**
1. Traverse parse tree.
2. Check types and declarations.
3. If error, report and attempt recovery.
4. Annotate tree with semantic info.

## 5. Code Optimization Flowchart
**Description:**
Shows IR input, optimization passes (dead code elimination, constant folding, loop optimization), and output of optimized IR.
**Steps:**
1. Input intermediate code.
2. Apply local/global optimizations.
3. Output optimized code.

## 6. Error Handling Flowchart
**Description:**
General error detection, reporting, and recovery process for all phases.
**Steps:**
1. Detect error in current phase.
2. Report error with details.
3. Attempt recovery (panic mode, phrase-level, etc.).
4. Continue or terminate based on severity.

---
**Tip:** Practice drawing these flowcharts and explaining each step for exam confidence.
