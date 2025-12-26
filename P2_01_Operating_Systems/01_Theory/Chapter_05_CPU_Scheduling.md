# Chapter 05: CPU Scheduling

## 1. Introduction to CPU Scheduling
CPU scheduling is a core function of the operating system, responsible for deciding which process in the ready queue should be allocated the CPU next. The goal is to maximize CPU utilization, system throughput, and provide a responsive user experience.

### Types of Scheduling
- **Long-term (Job) Scheduling:** Decides which jobs are admitted to the system for processing.
- **Medium-term Scheduling:** Swaps processes in and out of memory to control the degree of multiprogramming.
- **Short-term (CPU) Scheduling:** Selects from among the ready processes in memory which one will be executed next by the CPU.

## 2. Scheduling Concepts and Criteria

### Key Scheduling Criteria
- **CPU Utilization:** Aim to keep the CPU as busy as possible (typically 40–90%).
- **Throughput:** Number of processes completed per unit time.
- **Turnaround Time:** Total time taken from process submission to completion (waiting + execution + I/O).
- **Waiting Time:** Total time a process spends in the ready queue.
- **Response Time:** Time from process submission to first response (important for interactive systems).
- **Fairness:** Ensures all processes get a fair share of CPU.
- **Predictability:** Consistent response and turnaround times.

## 3. Scheduling Algorithms (with Examples)

### First-Come, First-Served (FCFS)
- **Description:** Processes are scheduled in the order they arrive.
- **Implementation:** Uses a FIFO queue.
- **Advantages:** Simple, easy to implement.
- **Disadvantages:** Can cause long waiting times (convoy effect), poor average turnaround time.
- **Example:**
  - Processes: P1 (24ms), P2 (3ms), P3 (3ms)
  - Order: P1 → P2 → P3
  - Gantt Chart: | P1 | P2 | P3 |
  - Waiting times: P1=0, P2=24, P3=27
  - Average waiting time: (0+24+27)/3 = 17ms

### Shortest Job First (SJF)
- **Description:** Process with the shortest CPU burst is scheduled next.
- **Types:**
  - **Non-preemptive SJF:** Once a process starts, it runs to completion.
  - **Preemptive SJF (Shortest Remaining Time First, SRTF):** If a new process arrives with a shorter burst, it preempts the current process.
- **Advantages:** Optimal for minimum average waiting time.
- **Disadvantages:** Requires knowledge of future burst times, risk of starvation for long jobs.
- **Example:**
  - Processes: P1 (6ms), P2 (8ms), P3 (7ms), P4 (3ms)
  - Order: P4 → P1 → P3 → P2
  - Gantt Chart: | P4 | P1 | P3 | P2 |
  - Waiting times: P4=0, P1=3, P3=9, P2=16
  - Average waiting time: (0+3+9+16)/4 = 7ms

### Priority Scheduling
- **Description:** Each process is assigned a priority; highest priority runs first.
- **Types:** Preemptive and non-preemptive.
- **Advantages:** Important tasks can be prioritized.
- **Disadvantages:** Starvation of low-priority processes (can be solved by aging).
- **Example:**
  - Priorities: P1 (2), P2 (1), P3 (3)
  - Order: P2 → P1 → P3
  - Gantt Chart: | P2 | P1 | P3 |

### Round Robin (RR)
- **Description:** Each process gets a fixed time quantum (e.g., 4ms) in turn.
- **Advantages:** Good for time-sharing systems, fair allocation.
- **Disadvantages:** Context switching overhead, performance depends on quantum size.
- **Example:**
  - Time quantum = 4ms
  - Processes: P1 (10ms), P2 (4ms), P3 (5ms)
  - Gantt Chart: | P1(4) | P2(4) | P3(4) | P1(6) | P3(1) |

### Multilevel Queue Scheduling
- **Description:** Processes are divided into queues (e.g., foreground, background), each with its own scheduling algorithm.
- **Advantages:** Separates processes by type or priority.
- **Disadvantages:** Rigid, processes cannot move between queues.

### Multilevel Feedback Queue
- **Description:** Like multilevel queue, but processes can move between queues based on behavior and age.
- **Advantages:** More flexible, reduces starvation.
- **Parameters:** Number of queues, scheduling algorithms for each, method for promotion/demotion.

## 4. Algorithm Evaluation

### Gantt Charts
- Visual tool to represent the order and duration of process execution.
- Useful for calculating waiting and turnaround times.

### Performance Metrics
- **Average Waiting Time:** Mean of waiting times for all processes.
- **Average Turnaround Time:** Mean of turnaround times for all processes.
- **CPU Utilization and Throughput:** Used to compare algorithms.

### Example Calculation
Given processes with burst times: P1=10, P2=5, P3=8 (FCFS order: P1, P2, P3)
- Waiting times: P1=0, P2=10, P3=15
- Turnaround times: P1=10, P2=15, P3=23
- Average waiting time: (0+10+15)/3 = 8.33ms
- Average turnaround time: (10+15+23)/3 = 16ms

## 5. Multiple-Processor Scheduling
- **Symmetric Multiprocessing (SMP):** All processors are peers; processes can run on any processor. Load balancing is important.
- **Asymmetric Multiprocessing:** One processor is master, others execute only assigned tasks.
- **Processor Affinity:** Process tends to run on the same processor to improve cache performance.
- **Load Balancing:** Distributes processes evenly across processors.

## 6. Real-Time Scheduling
- **Hard Real-Time Systems:** Tasks must be completed within strict deadlines (e.g., medical systems, flight control).
- **Soft Real-Time Systems:** Deadlines are important but not absolute (e.g., multimedia, video streaming).
- **Algorithms:**
  - **Rate-Monotonic Scheduling (RMS):** Static priority based on task period. Shorter period = higher priority.
  - **Earliest Deadline First (EDF):** Dynamic priority based on earliest deadline.
  - **Least Laxity First (LLF):** Priority based on least slack time.

## 7. Starvation and Aging
- **Starvation:** A process waits indefinitely due to scheduling policy (e.g., low-priority process in priority scheduling).
- **Aging:** Gradually increases the priority of waiting processes to prevent starvation.

## 8. Advanced Topics
- **Context Switching:** The act of saving the state of a process and loading the state of another. Too frequent context switches can degrade performance.
- **Dispatcher:** The component that gives control of the CPU to the process selected by the scheduler.
- **Preemptive vs Non-Preemptive Scheduling:**
  - **Preemptive:** OS can suspend a running process to start another.
  - **Non-Preemptive:** Once a process starts, it runs to completion or blocks.

---
## Advanced Topics
- **CFS Details:** RB-tree keyed by vruntime; fairness via proportional CPU shares.
- **Affinity & NUMA:** Scheduler considers CPU affinity, locality; load balancing across cores/sockets.
- **RT Scheduling:** RM vs EDF, priority inversion handling, latency tuning for SCHED_FIFO/RR.
- **Multi-Level Feedback Queues:** Adaptive quanta, demotion/promotion based on behavior.
- **Work-Conserving vs Non-Conserving:** Throughput vs latency trade-offs.
- **Latency-Sensitive Workloads:** Isolation via cgroups, priority boosting, CPU shielding.
- **Energy-Aware Scheduling:** Frequency scaling, idle states impacting scheduling decisions.
