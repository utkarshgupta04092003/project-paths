# 09. Race Condition Hunt

Build a tool that finds race conditions (results that depend on which task moves first). It helps developers repeat faults that normally appear only once in a while.

**Time:** about 22–30 hours

Before you start, you should know recursion, functions, shared data and the basics of threads or other concurrent tasks.

## What to build

- Model a task as a list of small steps. A step cannot be interrupted. Each task has its own local values and shares the rest.
- `lock X` can run only when X is free, and takes it. `unlock X` frees it. A task waiting for a lock cannot be chosen.
- Run every possible schedule, such as `ABAB`, from fresh data. Try tasks in letter order.
- Check a rule after each finished run. Report total runs, failures and the first failing schedule.
- A deadlock is when unfinished tasks all wait. Count it as a finished, failed run.
- Replay one schedule with a trace of each step and the shared values. A finished, waiting or unknown task gives `cannot run`.

## Sample problems

Each line is one step. Parts joined by `;` belong to the same step.

```text
P1 counter, x=0; tasks A, B; rule: x=2
    r = x
    x = r + 1

P2 tickets, left=1, sold=0; tasks A, B; rule: sold=1
    ok = left > 0
    if ok: left = left - 1; sold = sold + 1

P3 transfers, one=100, two=100; rule: no deadlock, total=200
    A: lock L1            B: lock L2
       lock L2               lock L1
       one-=10; two+=10      two-=20; one+=20
       unlock L1; L2         unlock L1; L2

P4 stock=5; tasks A, B; rule: stock=3
    r = stock
    lock S
    stock = r - 1
    unlock S
```

## Build and check

1. Build the step runner. Replaying P1 as `AABB` ends with x=2. `ABAB` ends with x=1.
2. Explore everything. P1: 6 runs, 4 fail, first `ABAB`. P2: 6 runs, 4 fail, first `ABAB`. P3: 4 runs, 2 deadlocks, first `AB`. P4: 10 runs, 6 fail, first `AABAABBB`. Add task C to P2: 90 runs, 72 fail, first `ABABCC`.
3. Fix each problem with locks, without removing steps or merging them. P1, P2 (two tasks) and P4 then have 2 runs; three-task P2 has 6; P3 has 2. None fail.
4. Write P2 with real threads or concurrent tasks. Before the fix, put a lock around the sale only, so it stays one step, and make both tasks pause after the check, outside the lock, until both arrive: all 100 trials sell 2. Remove that pause, widen the lock to cover check and sale, and run 1,000 trials: each sells 1.

## Hints

- Explore by choosing one runnable task, then repeat from the new state.
- Copy the state before branching, or replay from the start.
- Think about where a lock must begin, not only whether one exists.

## Check your findings

| Problem and schedule | Right | Wrong |
| :--- | ---: | ---: |
| P1 `ABAB` | x=2 | x=1 |
| P2 `ABAB` | sold=1, left=0 | sold=2, left=-1 |
| P3 `AB` | both finish | each holds one lock and waits |
| P4 `AABAABBB` | stock=3 | stock=4 |

The causes: P1 reads and writes apart. P2 checks and acts apart. P3 takes locks in opposite orders. P4 locks the write but reads before the lock.

The fixes: hold one lock from the first read to the last write in P1, P2 and P4. Take L1 before L2 in both P3 tasks.

## Extra challenge

Skip states already explored, keep the same list of distinct failures, and measure how many fewer steps you run.
