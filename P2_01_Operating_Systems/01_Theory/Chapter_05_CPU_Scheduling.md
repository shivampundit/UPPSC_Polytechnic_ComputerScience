# Chapter 5: CPU Scheduling

## Scheduling Concepts

### Scheduling Criteria

| Criterion | Goal | Optimize |
|---|---|---|
| **CPU utilization** | Keep CPU busy | Maximize |
| **Throughput** | Processes completed per time unit | Maximize |
| **Turnaround time** | Total time from submission to completion | Minimize |
| **Waiting time** | Time spent in ready queue | Minimize |
| **Response time** | Time from submission to first response | Minimize |

### Scheduler Types

| Scheduler | Frequency | Decides |
|---|---|---|
| **Long-term (Job)** | Infrequent | Which jobs enter the ready queue from job pool |
| **Short-term (CPU)** | Very frequent | Which ready process gets CPU next |
| **Medium-term** | Occasional | Swap processes in/out of memory |

### Preemptive vs. Non-Preemptive

| Type | Description |
|---|---|
| **Non-preemptive** | Process keeps CPU until it finishes or blocks |
| **Preemptive** | OS can forcibly remove process from CPU (time slice, priority) |

---

## Scheduling Algorithms

### FCFS (First-Come, First-Served)

Non-preemptive. Processes served in arrival order.

**Example:**

| Process | Arrival | Burst |
|---|---|---|
| P1 | 0 | 24 |
| P2 | 0 | 3 |
| P3 | 0 | 3 |

```
Gantt: |──── P1 ────|─ P2 ─|─ P3 ─|
       0          24     27     30

Waiting: P1=0, P2=24, P3=27 → Average = 17
```

**Convoy effect:** Short processes stuck behind long process.

### SJF (Shortest Job First)

Non-preemptive. Select process with smallest burst time.

| Process | Arrival | Burst |
|---|---|---|
| P1 | 0 | 6 |
| P2 | 0 | 8 |
| P3 | 0 | 7 |
| P4 | 0 | 3 |

```
Gantt: |─ P4 ─|── P1 ──|── P3 ──|── P2 ──|
       0     3       9       16       24

Waiting: P4=0, P1=3, P3=9, P2=16 → Average = 7
```

Optimal for minimizing average waiting time (among non-preemptive). Problem: starvation of long processes.

### SRTF (Shortest Remaining Time First)

Preemptive version of SJF. If new process arrives with shorter remaining time, preempt current.

| Process | Arrival | Burst |
|---|---|---|
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 9 |
| P4 | 3 | 5 |

```
Gantt: |P1|── P2 ──|── P4 ──|─── P1 ────|───── P3 ─────|
       0  1       5       10         17            26

Waiting: P1=(0-0)+(10-1)=9, P2=0, P3=17-2=15, P4=5-3=2
Average = (9+0+15+2)/4 = 6.5
```

### Priority Scheduling

Each process has a priority. Select highest priority process. Can be preemptive or non-preemptive.

**Starvation:** Low-priority processes may never execute.
**Solution: Aging** — gradually increase priority of waiting processes.

### Round Robin (RR)

Preemptive. Each process gets a fixed **time quantum** $q$. After $q$, process is moved to end of ready queue.

| Process | Burst |
|---|---|
| P1 | 24 |
| P2 | 3 |
| P3 | 3 |

Time quantum $q = 4$:

```
Gantt: |P1|P2|P3|P1|P1|P1|P1|P1|
       0  4  7 10 14 18 22 26 30

Waiting: P1=(10-4)=6+...=6, P2=4, P3=7
```

| q too small | q too large |
|---|---|
| Too many context switches (overhead) | Degenerates to FCFS |

Typical $q$: 10–100 ms.

### Multilevel Queue Scheduling

Ready queue partitioned into separate queues by process type:

```
┌─────────────────────────┐ Highest priority
│ System processes         │
├─────────────────────────┤
│ Interactive processes    │
├─────────────────────────┤
│ Batch processes          │
└─────────────────────────┘ Lowest priority
```

Each queue can have its own scheduling algorithm. Fixed priority between queues or time-slice between queues.

### Multilevel Feedback Queue

Processes can **move between queues** based on behavior:
- CPU-bound processes move to lower-priority queues
- I/O-bound processes move to higher-priority queues

```
Queue 0 (RR, q=8)   ← new processes enter here
   │ (if not done)
   ↓
Queue 1 (RR, q=16)
   │ (if not done)
   ↓
Queue 2 (FCFS)       ← long CPU-bound processes end here
```

---

## Algorithm Comparison

| Algorithm | Preemptive | Starvation | Optimal | Key Feature |
|---|---|---|---|---|
| **FCFS** | No | No | No | Simple, convoy effect |
| **SJF** | No | Yes (long jobs) | Yes (avg wait) | Needs burst prediction |
| **SRTF** | Yes | Yes | Yes (avg wait) | Preemptive SJF |
| **Priority** | Either | Yes (low priority) | No | Needs aging |
| **Round Robin** | Yes | No | No | Fair, time-shared |
| **MLQ** | Either | Yes (lower queues) | No | Process classification |
| **MLFQ** | Yes | No (with aging) | No | Adaptive, practical |
