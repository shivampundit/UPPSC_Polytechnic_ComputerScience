
# Solved Numerical Problems

## Problem 1: DFA State Calculation
**Q:** Construct a DFA to recognize binary strings that end with "01". How many states are required?
**Solution:**
1. Start with initial state (q0).
2. q0: Start state, on '0' stay in q0, on '1' go to q1.
3. q1: On '0' go to q2, on '1' stay in q1.
4. q2: On '1' go to q3 (accepting), on '0' go to q0.
5. q3: Accepting state for strings ending with "01".
**Total states required:** 4

## Problem 2: Regular Expression to NFA
**Q:** Convert the regular expression (a|b)*abb to an NFA.
**Solution:**
1. Construct NFA for (a|b)* (loop for a and b).
2. Add transitions for 'a', then 'b', then 'b' in sequence.
3. Final state is accepting.
4. Draw the NFA with appropriate transitions.

## Problem 3: Parse Tree Construction
**Q:** Draw the parse tree for the expression: (3 + 4) * 5 using the grammar:
E → E + T | T
T → T * F | F
F → (E) | num
**Solution:**
1. Start with E.
2. E → T
3. T → T * F
4. T → F (for left T)
5. F → (E)
6. E → E + T inside parentheses
7. E → T (for left E)
8. T → F (for left T)
9. F → num (3)
10. T → F (for right T)
11. F → num (4)
12. F → num (5) for rightmost F
13. Build tree with these expansions.

## Problem 4: Stack Usage in Recursive Calls
**Q:** If a recursive function is called 10 times and each activation record is 32 bytes, what is the total stack space used?
**Solution:**
Total stack space = 10 × 32 = **320 bytes**

## Problem 5: Code Optimization
**Q:** Optimize the following code segment:
```
int a = 2 * 4;
int b = a + 0;
int c = b * 1;
```
**Solution:**
1. `2 * 4` → `8` (constant folding)
2. `a + 0` → `a` (removing addition with zero)
3. `b * 1` → `b` (removing multiplication by one)
Optimized code:
```
int a = 8;
int b = a;
int c = b;
```

## Problem 6: Symbol Table Entry
**Q:** Insert the variable `float avg` with address 3000 and value 75.5 into a symbol table.
**Solution:**
| Name | Type  | Scope  | Address | Value |
|------|-------|--------|---------|-------|
| avg  | float | local  | 3000    | 75.5  |
