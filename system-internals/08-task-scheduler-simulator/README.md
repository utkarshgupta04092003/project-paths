# 08. Task Scheduler Simulator

Build a simulator that shows how one processor shares time between tasks. It helps students compare scheduling rules.

**Time:** about 18–24 hours

Before you start, you should know how to use queues, sort by several keys, and update state one time step at a time.

## What to build

- Read lines `id arrival burst priority`. Burst is the work needed, in ticks (time steps). Lower priority numbers are more urgent. Reject repeated IDs, negative arrival, or burst below 1, naming the line.
- `fcfs`: earliest arrival first. `sjf`: shortest burst, never interrupting. `srtf`: shortest remaining work, chosen each tick. `priority`: most urgent, chosen each tick.
- Break ties by earlier arrival, then ID in text order.
- `rr Q` (round robin): each task runs at most Q ticks, then joins the queue's end. Tasks arriving at that moment join first; equal arrivals join in ID order. Reject Q below 1.
- Print a timeline such as `A 0-5`, merging touching pieces of one task and showing `idle`. For each task print finish, turnaround (finish − arrival), waiting (turnaround − burst), and response (first start − arrival).
- Print averages with two decimals. An empty input has no timeline and averages of 0.00.

## Sample tasks

```text
A 0 5 2
B 1 3 1
C 2 8 3
D 3 2 2
E 20 2 1
```

## Build and check

1. `fcfs`: `A 0-5, B 5-8, C 8-16, D 16-18, idle 18-20, E 20-22`. Average turnaround 8.60, waiting 4.60.
2. `sjf`: order A, D, B, C, idle, E; averages 7.20 and 3.20. `srtf`: `A 0-1, B 1-4, D 4-6, A 6-10, C 10-18, idle 18-20, E 20-22`; turnaround 6.80, waiting 2.80, response 1.80.
3. `rr 2`: `A 0-2, B 2-4, C 4-6, A 6-8, D 8-10, B 10-11, C 11-13, A 13-14, C 14-18, idle 18-20, E 20-22`; averages 9.80, 5.80, response 1.60. `rr 100` matches `fcfs`. `priority`: `A 0-1, B 1-4, A 4-8, D 8-10, C 10-18, idle 18-20, E 20-22`; averages 7.20, 3.20, response 2.60.
4. Generate `L 0 10 5`, plus `H1` to `H100`, where `Hn n-1 1 1` (so `H1` arrives at 0). Under `priority`, L finishes at 110. Under `rr 2`, L finishes at 35 and waits 25. Both end all work at 110.

## Hints

- Keep the chooser separate from the clock and the reports.
- In round robin, add arrivals before putting back the running task.

## Extra challenge

Add aging: a waiting task slowly becomes more urgent. Show how it changes L's finish.
