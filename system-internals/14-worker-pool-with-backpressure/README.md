# 14. Worker Pool with Backpressure

Build a job runner with a fixed number of workers and a limited waiting line. Backpressure means refusing new work when full, so a busy program (say, one making image thumbnails) does not run out of memory.

**Time:** about 13–18 hours

Before you start, you should know threads or async tasks, and locks or message channels.

## What to build

- Two workers, `w1` and `w2`, run jobs at the same time. The queue holds at most 3 waiting jobs.
- `submit ID TRIES` prints, checking in this order: `closed`; `duplicate` (ID was accepted before); `started wN` (lowest idle worker); `queued`; or `busy`. TRIES is the maximum number of attempts, 1 or more.
- Each job blocks until told `ok ID` or `err ID`; `err` makes it throw. If it is not running, print `not running`. A thrown error must not kill the worker.
- A freed worker takes the oldest waiting job. A failed job with tries left joins the back of the queue after that take. If the queue was empty, the same worker restarts it at once.
- `cancel ID` prints `cancelled` for a waiting job, `running` for a running one, else `unknown`.
- `drain` refuses new jobs but finishes waiting jobs and retries. `stop` refuses new jobs, discards waiting jobs (printing `discarded ID`, oldest first) and allows no retries. Both print `drained` once, when nothing is running or waiting.
- `status` prints `w1=ID w2=ID queue=ID,ID`, using `-` for empty. Handle one command fully before reading the next.

## Sample commands

```text
submit A 1
submit B 2
submit C 1
submit D 3
submit E 1
submit F 1
submit A 1
err B
submit G 1
cancel E
submit F 1
err A
ok C
err D
ok B
err D
drain
submit H 1
err D
ok F
```

## Build and check

1. Run lines 1–7. A and B start, C, D and E are queued, F is `busy`, the second A is `duplicate`. Status: `w1=A w2=B queue=C,D,E`.
2. Run lines 8–13. After `err B`: `w1=A w2=C queue=D,E,B`. G is `busy`. E is cancelled. F is now queued. After `err A`: `w1=D w2=C queue=B,F`. After `ok C`: `w1=D w2=B queue=F`.
3. Run the rest. After `err D`: `w1=F w2=B queue=D`. After `ok B`: `w1=F w2=D queue=-`. The next `err D` restarts D on w2. H is `closed`. The last `err D` fails D for good, and `ok F` prints `drained`. Done: B, C, F. Failed: A, D. Attempts started: 8.
4. In a new pool, submit P (2 tries), Q, R, S (1 each), then `stop`: R and S are discarded. Submit T: `closed`. `err P` fails P without retry; `ok Q` prints `drained`. Then, in another new pool, let jobs finish by themselves: four threads submit jobs 1–1000, retrying whenever `busy`, with 2 tries each. A job whose number divides by 7 always throws. Expect 858 done, 142 failed, 1142 attempts, never more than 2 running or 3 waiting.

## Hints

- Protect workers, queue and counters with one lock.
- For tests, wait for a signal that the pool has settled; do not sleep.

## Extra challenge

Cancel a waiting job automatically after a deadline on a test-controlled clock.
