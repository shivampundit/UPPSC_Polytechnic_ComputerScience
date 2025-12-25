# Chapter-Wise Numerical Problems

## Chapter 01: Introduction and History
*No direct numericals, but understanding AI milestones and timelines is important for factual recall.*

## Chapter 02: Intelligent Agents
**Problem 1:**
An agent receives the following percept sequence: [Clean, Dirty, Dirty]. If it is a simple reflex agent for a vacuum cleaner, what actions will it take?

**Solution:**
For each percept:
- Clean: Move to next location
- Dirty: Suck dirt
Sequence of actions: Move, Suck, Suck

## Chapter 03: Computer Vision and NLP
**Problem 2:**
Given a 3x3 grayscale image matrix:
| 100 | 120 | 130 |
|-----|-----|-----|
| 110 | 140 | 150 |
| 120 | 160 | 170 |
Calculate the mean pixel value.

**Solution:**
Sum = 100+120+130+110+140+150+120+160+170 = 1200
Mean = 1200 / 9 = 133.33

## Chapter 04: Search Strategies
**Problem 3:**
In a graph, the cost from start to node A is 4, from A to goal is 6. If A* uses f(n) = g(n) + h(n), what is f(A)?

**Solution:**
g(A) = 4, h(A) = 6
f(A) = 4 + 6 = 10

## Chapter 05: Knowledge Representation
**Problem 4:**
Given the following facts:
- All humans are mortal.
- Socrates is a human.
Use deductive reasoning to infer if Socrates is mortal.

**Solution:**
Premise 1: All humans are mortal.
Premise 2: Socrates is a human.
Conclusion: Socrates is mortal.

## Chapter 06: Machine Learning and Pattern Recognition
**Problem 5:**
A dataset has the following values for a binary classification:
Actual: [1, 0, 1, 1, 0]
Predicted: [1, 0, 0, 1, 1]
Calculate the accuracy.

**Solution:**
Correct predictions: 1 (match), 0 (match), 1 (no), 1 (match), 0 (no) → 3 correct
Accuracy = (3/5) × 100% = 60%
