# Chapter 3: Scheduling — PERT, CPM, and Gantt Charts

## Project Scheduling Fundamentals

Scheduling determines the timeline for completing project tasks, considering dependencies, resource constraints, and deadlines. The schedule transforms the WBS into a time-based plan.

### Scheduling Objectives

1. Identify the **minimum project duration** given dependencies
2. Determine the **critical path** — the longest path with no slack
3. Identify tasks with **float/slack** that can be delayed without affecting the deadline
4. Enable **resource allocation** and workload balancing

### Scheduling Terminology

| Term | Definition |
|---|---|
| **Activity** | A task or work package that consumes time and resources |
| **Milestone** | A zero-duration event marking a significant point |
| **Dependency** | A relationship requiring one activity to precede another |
| **Duration** | Time required to complete an activity |
| **Predecessor** | Activity that must complete before the current one starts |
| **Successor** | Activity that cannot start until the current one finishes |
| **Critical Path** | Longest path through the network — determines minimum project duration |
| **Float (Slack)** | Amount of time an activity can be delayed without affecting project end date |

### Dependency Types

| Type | Notation | Meaning | Example |
|---|---|---|---|
| Finish-to-Start (FS) | A → B | B starts after A finishes | Code → Test |
| Start-to-Start (SS) | A ≈→ B | B starts when A starts | Design and Documentation in parallel |
| Finish-to-Finish (FF) | A →≈ B | B finishes when A finishes | Coding finishes when integration finishes |
| Start-to-Finish (SF) | A ≈→≈ B | B finishes when A starts | Rare — shift handover |

---

## Network Diagrams

### Activity-on-Node (AON) Representation

Each node represents an activity with its attributes:

```
┌──────────────────────┐
│  ES │ Duration │  EF  │
├──────────────────────┤
│     Activity Name    │
├──────────────────────┤
│  LS │  Float   │  LF  │
└──────────────────────┘

ES = Early Start, EF = Early Finish
LS = Late Start,  LF = Late Finish
Float = LS - ES = LF - EF
```

---

## CPM (Critical Path Method)

CPM uses deterministic (single) time estimates for each activity.

### CPM Algorithm

**Forward Pass** (calculate ES and EF — left to right):
- ES(Start) = 0
- EF = ES + Duration
- ES(successor) = max(EF of all predecessors)

**Backward Pass** (calculate LF and LS — right to left):
- LF(End) = EF(End) = project duration
- LS = LF - Duration
- LF(predecessor) = min(LS of all successors)

**Float** = LS - ES = LF - EF
**Critical Path:** All activities with Float = 0

### CPM Worked Example

| Activity | Duration (weeks) | Predecessors |
|---|---|---|
| A | 3 | — |
| B | 4 | — |
| C | 2 | A |
| D | 5 | A |
| E | 3 | B |
| F | 2 | C, E |
| G | 4 | D, F |

**Network Diagram:**

```
         [A:3]──→[C:2]──→
        ↗                  ↘
Start─→                    [F:2]──→[G:4]──→ End
        ↘                  ↗
         [B:4]──→[E:3]──→
         
           ↗ [D:5] ──────────────→ ↗
```

**Forward Pass:**

| Activity | ES | Duration | EF |
|---|---|---|---|
| A | 0 | 3 | 3 |
| B | 0 | 4 | 4 |
| C | 3 | 2 | 5 |
| D | 3 | 5 | 8 |
| E | 4 | 3 | 7 |
| F | max(5,7) = 7 | 2 | 9 |
| G | max(8,9) = 9 | 4 | **13** |

**Project Duration = 13 weeks**

**Backward Pass:**

| Activity | LF | Duration | LS | Float |
|---|---|---|---|---|
| G | 13 | 4 | 9 | 0 |
| F | 9 | 2 | 7 | 0 |
| D | 9 | 5 | 4 | 1 |
| E | 7 | 3 | 4 | 0 |
| C | 7 | 2 | 5 | 2 |
| B | 4 | 4 | 0 | 0 |
| A | min(5,4) = 4 | 3 | 1 | 1 |

**Critical Path:** B → E → F → G (Float = 0 for all)

**Critical Path Duration:** 4 + 3 + 2 + 4 = 13 weeks ✓

---

## PERT (Program Evaluation and Review Technique)

PERT uses **three time estimates** per activity to handle uncertainty:

| Estimate | Symbol | Description |
|---|---|---|
| Optimistic | $a$ | Best-case duration (everything goes right) |
| Most Likely | $m$ | Most probable duration |
| Pessimistic | $b$ | Worst-case duration (everything goes wrong) |

### PERT Formulas

**Expected time:**
$$t_e = \frac{a + 4m + b}{6}$$

**Variance:**
$$\sigma^2 = \left(\frac{b - a}{6}\right)^2$$

**Standard deviation:**
$$\sigma = \frac{b - a}{6}$$

### PERT Worked Example

| Activity | a | m | b | $t_e$ | $\sigma^2$ | Predecessors |
|---|---|---|---|---|---|---|
| A | 1 | 3 | 5 | 3.0 | 0.44 | — |
| B | 2 | 4 | 6 | 4.0 | 0.44 | — |
| C | 1 | 2 | 3 | 2.0 | 0.11 | A |
| D | 3 | 5 | 7 | 5.0 | 0.44 | A |
| E | 2 | 3 | 4 | 3.0 | 0.11 | B |
| F | 1 | 2 | 3 | 2.0 | 0.11 | C, E |
| G | 2 | 4 | 6 | 4.0 | 0.44 | D, F |

Using $t_e$ values, the network analysis follows the same procedure as CPM.

**Critical path variance** = sum of variances along the critical path.
If critical path is B → E → F → G: $\sigma^2_{path} = 0.44 + 0.11 + 0.11 + 0.44 = 1.10$

$\sigma_{path} = \sqrt{1.10} = 1.05$ weeks

### Probability of Meeting a Deadline

Using the normal distribution:

$$Z = \frac{T_d - T_e}{\sigma_{path}}$$

Where $T_d$ = deadline, $T_e$ = expected project duration.

**Example:** Expected duration = 13 weeks, deadline = 15 weeks, $\sigma = 1.05$

$$Z = \frac{15 - 13}{1.05} = 1.90$$

From Z-table: P(Z ≤ 1.90) ≈ 0.971 → **97.1% probability** of meeting the 15-week deadline.

---

## CPM vs. PERT Comparison

| Feature | CPM | PERT |
|---|---|---|
| Time estimates | Single (deterministic) | Three (probabilistic) |
| Focus | **Cost-time trade-offs** | **Time uncertainty** |
| Duration calculation | Fixed | Expected value (beta distribution) |
| Probability analysis | Not built-in | Built-in (Z-scores) |
| Originally for | Construction projects | R&D, defense projects (Polaris missile) |
| Best for | Repetitive, well-known activities | Novel, uncertain activities |

---

## Bar Charts

### Milestone Chart

Shows key project milestones on a timeline.

```
Milestone               Month 1  Month 2  Month 3  Month 4  Month 5
Requirements Approved      ◆
Design Complete                     ◆
Prototype Ready                              ◆
Testing Complete                                       ◆
Release                                                          ◆
```

### Gantt Chart

Shows task durations as horizontal bars, dependencies as arrows.

```
Task            Week 1  Week 2  Week 3  Week 4  Week 5  Week 6
Requirements    ████████
Design                  ████████████████
  UI Design                     ████████
  DB Design             ████████
Coding                                  ████████████████
  Frontend                              ████████
  Backend                               ████████████████
Testing                                                 ████████
Deployment                                                      ██

Legend: ████ = task duration, ═══ = critical path
```

**Gantt Chart Advantages:**
- Easy to understand and communicate
- Shows task timing and overlap
- Good for tracking progress (shade completed portions)

**Gantt Chart Limitations:**
- Dependencies not always clear in complex projects
- Doesn't easily show critical path
- Becomes unwieldy for large projects (hundreds of tasks)

---

## Resource Leveling

When multiple tasks need the same resource simultaneously, resource leveling redistributes task timing to resolve conflicts:

```
Before leveling:               After leveling:
Task A: ████ (needs 2 devs)    Task A: ████
Task B: ████ (needs 2 devs)    Task B:     ████ (delayed)
Peak: 4 devs                   Peak: 2 devs
Available: 2 devs              Available: 2 devs ✓
```

Resource leveling may extend the project schedule but ensures feasible resource allocation.

---

## Schedule Compression

| Technique | Description | Risk |
|---|---|---|
| **Crashing** | Add resources to critical-path tasks to shorten them | Higher cost, diminishing returns |
| **Fast-tracking** | Overlap sequential tasks (do in parallel) | Rework risk if dependencies are real |

**Crash analysis:** For each critical-path activity, calculate cost per day saved and crash the cheapest first.
