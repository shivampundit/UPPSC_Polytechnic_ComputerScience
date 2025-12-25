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
