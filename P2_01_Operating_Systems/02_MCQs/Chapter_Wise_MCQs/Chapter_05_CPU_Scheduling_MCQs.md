# Operating Systems – Chapter 05: CPU Scheduling (MCQs)

1) Which algorithm can cause the convoy effect?
A. Round-robin
B. FCFS
C. Priority with aging
D. Multilevel feedback queue
Answer: B
Explanation: FCFS can lead to long queues behind a long job.

2) SJF scheduling is optimal for:
A. Minimizing average waiting time
B. Maximizing throughput only
C. Minimizing context switches
D. Real-time hard deadlines
Answer: A
Explanation: SJF minimizes average waiting time under certain conditions.

3) Round-robin scheduling uses a parameter called:
A. Burst time
B. Quantum (time slice)
C. Priority weight
D. Aging factor
Answer: B
Explanation: Time quantum determines preemption frequency.

4) Preemptive priority scheduling can lead to:
A. Zero waiting time
B. Starvation of low-priority processes
C. Only batch processing
D. No context switches
Answer: B
Explanation: High-priority processes may preempt and delay others.

5) Throughput refers to:
A. Number of processes completed per unit time
B. CPU utilization percentage only
C. Average turnaround time
D. Average response time
Answer: A
Explanation: Throughput measures completion rate.

6) Response time is the time from:
A. Arrival to completion
B. Arrival to first CPU allocation
C. Start to I/O finish
D. Completion to exit
Answer: B
Explanation: Response time = time to first response from scheduler.

7) Aging is used to:
A. Increase priority of long-waiting processes to prevent starvation
B. Decrease priority of long-waiting processes
C. Remove low-priority processes
D. Increase time quantum
Answer: A
Explanation: Aging gradually increases priority of waiting processes.

8) Multilevel feedback queue differs from multilevel queue because it:
A. Allows movement between queues based on behavior
B. Fixes process queues permanently
C. Has no priorities
D. Is non-preemptive
Answer: A
Explanation: Feedback queues adapt priorities and time quanta dynamically.

9) In SRTF, preemption occurs when:
A. A process blocks on I/O
B. A new process with shorter remaining time arrives
C. Context switch completes
D. The process terminates
Answer: B
Explanation: SRTF preempts if a shorter remaining job appears.

10) Turnaround time equals:
A. Waiting + burst
B. Arrival to completion (including waiting + burst + I/O)
C. Response + waiting
D. Burst only
Answer: B
Explanation: Turnaround spans full lifecycle from arrival to completion.

11) FCFS tends to suffer from:
A. Convoy effect (short jobs stuck behind long jobs)
B. Preemption overhead
C. Starvation only
D. No variability in waiting time
Answer: A
Explanation: Long jobs delay shorter ones in FCFS.

12) RR (Round Robin) time quantum too large approximates:
A. SJF
B. FCFS
C. Priority scheduling
D. EDF
Answer: B
Explanation: Large quantum behaves like FCFS; small quantum increases context switches.

13) SJF optimality applies to:
A. Minimizing average waiting time when burst times are known
B. Minimizing turnaround always
C. Real-time deadlines only
D. IO-bound processes only
Answer: A
Explanation: SJF minimizes average waiting given perfect knowledge.

14) Multilevel queues separate processes by:
A. Arrival time
B. Foreground/background, system/user, or type (interactive/batch)
C. Username only
D. File size
Answer: B
Explanation: Queues categorize processes with distinct scheduling policies.

15) Linux Completely Fair Scheduler (CFS) uses:
A. Priority-only queue
B. Red-black tree of runnable tasks with virtual runtime
C. FCFS list
D. EDF only
Answer: B
Explanation: CFS ensures fairness via vruntime and RB-tree structure.

16) Real-time scheduling can use:
A. Rate Monotonic (RM) and Earliest Deadline First (EDF)
B. FCFS only
C. Round Robin only
D. SJF only
Answer: A
Explanation: RM (fixed priority) and EDF (dynamic priority) are classic RT algorithms.

17) Aging helps by:
A. Lowering burst time
B. Gradually increasing priority of waiting processes to prevent starvation
C. Reducing IO
D. Increasing context switches
Answer: B
Explanation: Aging raises priority of long-waiting tasks.

18) Throughput measures:
A. Number of processes completed per time unit
B. Average response time
C. Memory usage
D. Disk bandwidth only
Answer: A
Explanation: Throughput indicates system productivity.

19) Response time is:
A. Time from arrival to first CPU allocation
B. Total execution time
C. IO time only
D. Time to termination
Answer: A
Explanation: Response time focuses on initial CPU service delay.

20) Preemptive scheduling allows:
A. Running process to be interrupted for a higher priority or shorter job
B. No interruptions
C. Only one process in system
D. FIFO device access
Answer: A
Explanation: Preemption improves responsiveness and fairness.
