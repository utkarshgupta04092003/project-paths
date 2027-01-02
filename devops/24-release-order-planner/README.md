# 24. Release Order Planner

Build a tool that finds a safe order for upgrading services that depend on each other. It helps a team avoid the moment when a new version talks to one it cannot understand.

**Time:** about 10–14 hours

Before you start, you should know how to run several small local web servers, read JSON, and search through states (breadth-first search: nearest states first).

## What to build

- Four services run as local processes, each reporting its number at `/version`. Versions and needs come from a file.
- A state (one version per service) is safe only if every running version's needs are met.
- One step moves one service one version up or down. `db` is one-way: it never moves down, because its data has changed shape.
- `check` takes a list of steps and reports the first refused one and why.
- `plan` prints a safe order with the fewest steps to a target. Among equal orders, compare step by step and prefer the service name earlier in the alphabet. Steps may move any service, even one already at its target.
- If there is no order, say `no safe order`. Reject an unknown version, an unsafe current state or an unsafe target with separate messages.
- `apply` performs a plan by restarting one process per step and checking its `/version`. It saves progress. A switch `fail-at N` makes step N fail: the old version of that service keeps running, and `apply` stops.

## Sample compatibility

Each service has versions 1, 2 and 3. All start at version 1.

| Running version | Needs |
| :--- | ---: |
| api 1, api 2 | db 1–2 |
| api 3 | db 2–3 |
| web 1 | api 1–2 |
| web 2 | api 2–3 |
| web 3 | api 3 |
| worker 1 | db 1–2 |
| worker 2 | api 2–3, db 2–3 |
| worker 3 | api 3, db 3 |
| db 1, 2, 3 | nothing |

A target is written as api, db, web, worker: `3,3,3,2` means `api` 3, `db` 3, `web` 3 and `worker` 2.

## Build and check

1. From `1,1,1,1`, `check` these lists. `web 2` is refused at step 1. `api 2, web 2, api 3` is refused at step 3, because of `db`. `api 3` is refused for skipping a version. `db 2, db 1` is refused at step 2.
2. Plan to `3,3,3,2`: `api 2, db 2, web 2, api 3, web 3, worker 2, db 3`. Planning to `3,3,3,3` gives the same order plus `worker 3`.
3. Apply the first plan with `fail-at 4`: the state is `2,2,2,1`. Planning again to `3,3,3,2` gives `api 3, web 3, worker 2, db 3`. Planning to `1,1,1,1` gives `no safe order`, but `1,2,1,1` gives `web 1, api 1`.
4. Reset every service to 1. Target `1,3,1,1` is unsafe and target `1,1,1,1` gives an empty plan. Target `web` 4 is unknown. Apply the plan to `3,3,3,2`. Then `1,1,1,1` has no safe order, while `3,3,2,2` needs only `web 2`. Finally, restart `web` by hand as version 1: planning reports an unsafe current state, read from the processes and not from your saved file.

## Hints

- Upgrading everything at once is not a step. What is true between steps?
- Remember states you have already visited.

## Extra challenge

Allow two services to move in one step, only when neither order of the two is safe alone. Find a needs table where this matters.
