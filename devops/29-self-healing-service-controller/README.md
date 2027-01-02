# 29. Self-Healing Service Controller

Build a controller that keeps the wanted number of healthy service copies running. It helps an operator recover from crashes and roll out versions without watching each process.

**Time:** about 16–24 hours

Before you start, you should know how to start and stop processes, call web endpoints and save state. Use ordinary local processes, not an existing orchestrator.

## What to build

- A file gives the wanted `count` and `version`. One `tick` command does one round.
- Copies are `web-1`, `web-2` and so on; numbers are never reused. A new copy gets the lowest free port from 7301. Stopping waits for the process to exit.
- A tick first drops exited copies and calls `/ready` once on each other copy. A copy answering 503 is not ready. Three failures in a row after it was ready: kill it.
- Then it makes changes, in the same tick: stop unready copies of an unwanted version; replace missing copies. Extra copies are stopped unready first, then highest number first.
- For a version change, keep at most one extra copy. While old copies exist, have one new copy starting. When a new one is ready, stop the lowest-numbered old one, then start the next if old ones remain.
- If a copy exits before ever being ready, wait before trying again: after the k-th such failure in a row for that version, start at tick `t + 2^(k−1)`, where `t` is the tick that drops the copy. A copy that exits right after starting is dropped by the next tick.
- Finally, write `services.json`, listing ready copies and ports. A restarted controller adopts running copies.

## Sample versions

A copy counts its own `/ready` calls, so timing is repeatable.

| Version | Behaviour |
| :--- | ---: |
| v1 | ready on the 1st call |
| v2 | ready on the 2nd call |
| v3 | exits at once |

A test request `/hang` makes one copy answer 503 from then on. After starting a copy, wait until it listens or exits.

## Build and check

1. Want 3 of `v1`. Tick 1 starts web-1 to web-3 on 7301–7303; the list is empty. Tick 2 lists all three. Tick 3 changes nothing.
2. Kill web-2. Tick 4 starts web-4 on 7302; tick 5 lists it. Hang web-1. Tick 6 removes it from the list. Tick 8 kills it and starts web-5 on 7301. Tick 9 lists web-3, web-4, web-5.
3. Want `v2`. Tick 10 starts web-6 on 7304. Ticks 12, 14 and 16 stop web-3, web-4 and web-5. Ticks 12 and 14 also start web-7 and web-8. Tick 16 lists web-6, web-7, web-8. From tick 9 on, never fewer than 3 are listed.
4. Want `v3`. Starts happen at ticks 17, 19, 22 and 27 (web-9 to web-12), while the three `v2` copies stay listed. After tick 28, want `v2`: tick 29 changes nothing. Want count 1: tick 30 stops web-8 and web-7. Restart the controller: tick 31 starts and stops nothing, and lists web-6.

## Hints

- Compare wanted state with what you observe, not with what you did last time.
- A saved process ID alone may belong to a different program later.
- Print the reason for every action.

## Extra challenge

Manage a second service, `api`, and start `web` copies only while at least one `api` copy is listed.
