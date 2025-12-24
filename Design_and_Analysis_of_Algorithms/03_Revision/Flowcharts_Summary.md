# Flowcharts Summary - Design and Analysis of Algorithms

## Algorithm Analysis Flowchart
```
[Problem] → [Design Algorithm] → [Analyze Complexity]
                                       ↓
                                [Time/Space OK?]
                                  ↙ No    ↘ Yes
                      [Optimize]          [Implement]
                          ↓                    ↓
                  [Re-analyze] ←         [Test & Deploy]
```

## Divide and Conquer Flowchart
```
[Problem of size n]
        ↓
[n ≤ base case?] → Yes → [Solve directly]
        ↓ No
[Divide into subproblems]
        ↓
[Recursively solve subproblems]
        ↓
[Combine solutions]
        ↓
[Return result]
```

## Greedy Algorithm Flowchart
```
[Initialize solution set S = ∅]
        ↓
[Sort/Order items by criterion]
        ↓
[For each item in order]
        ↓
[Can add to S?] → No → [Skip item]
        ↓ Yes
[Add to S]
        ↓
[All items processed?] → No → [Next item]
        ↓ Yes
[Return S]
```

## Dynamic Programming Flowchart
```
[Identify overlapping subproblems]
        ↓
[Define state/recursion]
        ↓
[Choose approach]
   ↙          ↘
[Top-down]    [Bottom-up]
Memoization   Tabulation
   ↓              ↓
[Initialize]  [Initialize table]
   ↓              ↓
[Recursive]   [Iterative fill]
   ↓              ↓
[Return]      [Return table[n]]
```

## Backtracking Flowchart
```
[Initialize solution]
        ↓
[Try next choice]
        ↓
[Valid?] → No → [Backtrack]
        ↓ Yes              ↓
[Add to solution]    [Remove last]
        ↓                  ↓
[Complete?] → Yes → [Report solution]
        ↓ No
[Recursive call]
```

**Use these flowcharts to understand algorithm flow!**
