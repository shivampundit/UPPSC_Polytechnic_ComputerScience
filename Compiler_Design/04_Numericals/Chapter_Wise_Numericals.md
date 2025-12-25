
# Chapter-Wise Numerical Problems

## Chapter 1: Introduction, Phases, Passes
**Q1:** If a compiler takes 2 seconds for lexical analysis, 3 seconds for syntax analysis, 1 second for semantic analysis, and 4 seconds for code generation, what is the total compilation time?
**Solution:**
Total time = 2 + 3 + 1 + 4 = **10 seconds**

## Chapter 2: Lexical Analysis
**Q2:** Given the regular expression `[a-zA-Z_][a-zA-Z0-9_]*`, how many valid identifiers can be formed with exactly 2 characters?
**Solution:**
First character: 26 (a-z) + 26 (A-Z) + 1 (_) = 53 options
Second character: 26 (a-z) + 26 (A-Z) + 10 (0-9) + 1 (_) = 63 options
Total = 53 × 63 = **3339 valid identifiers**

## Chapter 3: Syntax Analysis
**Q3:** For the grammar S → aSa | bSb | c, how many parse trees are possible for the string "abcba"?
**Solution:**
The string "abcba" can be derived in only one way using the given grammar, so **1 parse tree** exists.

## Chapter 4: Parsing Techniques
**Q4:** Given the input string "id + id * id" and the operator precedence ( * > + ), show the order of reductions in a shift-reduce parser.
**Solution:**
1. Shift id
2. Shift +
3. Shift id
4. Shift *
5. Shift id
6. Reduce id * id → F
7. Reduce id + F → E

## Chapter 5: Syntax-Directed Translation
**Q5:** Evaluate the postfix expression "3 4 5 * +" using a stack.
**Solution:**
1. Push 3
2. Push 4
3. Push 5
4. Pop 5 and 4, multiply: 4*5=20, push 20
5. Pop 20 and 3, add: 3+20=23
**Result:** 23

## Chapter 6: Symbol Tables and Runtime
**Q6:** If a function is called recursively 5 times and each activation record is 40 bytes, what is the total stack space used?
**Solution:**
Total stack space = 5 × 40 = **200 bytes**

## Chapter 7: Error Handling and Optimization
**Q7:** Given the code segment:
```
int x = 5;
int y = x * 2 + 0;
int z = y * 1;
```
After dead code elimination and constant folding, what is the optimized code?
**Solution:**
1. `x * 2 + 0` → `x * 2` (since +0 is redundant)
2. `y * 1` → `y` (since *1 is redundant)
Optimized code:
```
int x = 5;
int y = x * 2;
int z = y;
```
