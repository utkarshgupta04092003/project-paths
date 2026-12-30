# 17. Local Orchestrator Rollout Lab

Build a safe release command on an orchestrator (a system that keeps the wanted number of containers running) on your own computer. It helps a team release without watching every step by hand.

**Time:** about 12–18 hours

Before you start, you should know how to build container images and write a small web server. Install a free local Kubernetes cluster or a similar orchestrator.

## What to build

- Run 2 copies behind one stable service address. Each asks for 64 MiB of memory and may use at most 128 MiB.
- Set three probes (repeated health questions). Startup: `/live` every 2 seconds, up to 30 failures. Readiness (may it get traffic?): `/ready` every 2 seconds, 1 failure. Liveness (must it restart?): `/live` every 5 seconds, 3 failures.
- Updates add at most 1 extra copy, not counting copies that are shutting down, and never drop below 2 ready ones.
- `release <revision>` applies it and waits. If no new copy becomes ready for 90 seconds, restore the previous revision and exit with a failure code.
- Releasing the live revision reports `already live`. `rollback` returns to the previous successfully released revision.

## Sample app

`GET /version` returns the revision and copy name. `/eat?mb=N` allocates and keeps N MiB. `/hang` makes `/live` and `/ready` of that copy stop answering. When asked to stop, the app keeps serving for 5 seconds, then finishes open requests and exits.

| Revision | Behaviour |
| :--- | :--- |
| A, B | ready at once |
| C | runs, but `/ready` always returns 503 |
| D | exits at startup |
| E | starts listening after 40 seconds |

Write a load script that calls `/version` a few times a second on new connections. Run it inside the cluster or through a published service port: forwarding one port often sticks to one copy.

## Build and check

1. Release A. Two copies are ready, both answer within 40 calls, and their memory settings are 64 and 128 MiB. Release A again: `already live`.
2. Keep the load running. Release B: it succeeds, and then only B answers. Release C: at most 3 copies exist, not counting any shutting down, 2 B copies stay ready, C never answers, and the command fails. Release D: its restart count rises and it fails too. Through all of this, no request fails and B stays live.
3. Release E with the startup probe removed: its copy keeps restarting, and the release fails. Add the probe back and release E: it succeeds with 0 restarts. Run `rollback`: B is live.
4. Call `/eat?mb=200` once. One copy is killed for lack of memory, its restart count rises by 1, and both become ready again. Call `/hang` once: one copy stops getting traffic, then restarts. Delete one copy by hand: a copy with a new name replaces it. After each, 2 copies are ready.

## Hints

- The orchestrator's event list explains why a copy restarted.
- Some language runtimes refuse memory before the limit is reached. Check what `/eat` really allocates.
- A probe that restarts is stronger medicine than one that only removes traffic.

## Extra challenge

Add a rule that keeps at least 1 copy available while you empty a node (one machine in the cluster) in a two-node cluster.
