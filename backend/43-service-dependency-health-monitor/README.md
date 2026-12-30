# 43. Service Dependency Health Monitor

Build a monitor that tells a broken service apart from the services that only rely on it. It helps an on-call developer find where to start fixing.

**Time:** about 12–16 hours

Before you start, you should know how to run several small web servers on different ports, call one over HTTP with a timeout, and walk through a graph (items linked to other items).

## What to build

- Run four demo services. Each has `GET /health`, which returns `200` when its own process is well. It does not check other services. Each can also be told to wait 5 seconds before replying.
- The monitor reads a config file of names, addresses, and dependencies (services each one needs). It refuses to start on an unknown dependency name or a circle of dependencies.
- `POST /checks` runs one round: it checks every service once and returns `200` with the same body as `GET /status`. Rounds are numbered from 1. A check fails if there is no `200` within 2 seconds.
- A service fails only after 2 failed rounds in a row. One success clears the failure. A first success makes it healthy.
- `GET /status` returns `200` with `round` and, for each service, `status` and `causes`. A failed service is `down`. A healthy service with a failed direct or indirect dependency is `affected`. Other healthy services are `up`. Before any success or confirmed failure, the status is `unknown`. `causes` lists all failed dependencies, direct or indirect, in name order.
- `GET /incidents` returns `200` with `service`, `startRound`, and `endRound` (`null` while open), oldest first. An incident starts in the round a service becomes `down` and ends in the round its failure clears.
- Keep the round number, check history, and incidents after a monitor restart.

## Sample config

| Name | Address | Depends on |
| :--- | ---: | ---: |
| `data` | `localhost:9001` | nothing |
| `orders` | `localhost:9002` | `data` |
| `checkout` | `localhost:9003` | `orders` |
| `catalog` | `localhost:9004` | nothing |

## Build and check

1. Start everything. Status shows round 0 and all `unknown`. Run round 1: all are `up`, with no incidents.
2. Stop `data`. After round 2, all are still `up`. After round 3, `data` is `down`, `orders` and `checkout` are `affected` with cause `data`, and `catalog` is `up`. One incident starts at round 3.
3. Also stop `orders`. After round 4 it is still `affected`. After round 5 it is `down`, and `checkout` has causes `data` and `orders`. Restart the monitor: status still shows round 5, with two open incidents.
4. Start `data` and run round 6: `data` is `up`, `orders` stays `down`, and `checkout` has cause `orders`. Start `orders` and slow down `catalog`. After round 7, everything is `up`. After round 8, `catalog` is `down`. Remove the delay and run round 9: all are `up`. Incidents are `data` 3–6, `orders` 5–7, and `catalog` 8–9.

## Hints

- Store what each direct check found. Work out `affected` from that, not the other way round.
- A check that never returns should not hold up the whole round forever.

## Extra challenge

For each affected service, show the full path of names down to every failed dependency.
