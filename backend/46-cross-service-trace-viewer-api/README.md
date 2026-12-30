# 46. Cross-Service Trace Viewer API

Build an API that joins records from several services into one view of a request. It helps a developer see where a slow or failed request went.

**Time:** about 12–18 hours

Before you start, you should know how to pass HTTP headers from one service to another, work with tree-shaped data, and run four small servers together.

## What to build

- A span is one request step; a trace is all spans sharing a `traceId`. `POST /spans` takes `traceId`, `spanId`, `parentSpanId` (or `null`), `service`, `calls` (child steps started), `startMs`, `durationMs`, and `error` (true or false).
- Return `201` for a new span, `200` for an identical repeat, and `409` if its `traceId` and `spanId` exist with different fields. Return `400` for missing fields or negative numbers.
- `GET /traces/{traceId}` returns `200`, or `404` if no span exists. Include `spans` sorted by `startMs` then `spanId`, `durationMs`, `error`, `complete`, `orphans`, and `missingChildren`.
- Duration is latest end minus earliest start. Trace `error` is true if any span has one. `orphans` are span IDs whose parent is absent. `missingChildren` are IDs with fewer children than `calls`. A trace is complete with exactly one root (no parent) and both lists empty.
- Each returned span has `depth`: 0 for the root, parent plus 1 below it, or `null` if it cannot reach a root.
- Keep spans after restarts. Accept any arrival order.
- Add demo entrance, order, and storage services. Entrance calls order, which calls storage. They pass the IDs in headers and each sends one span before replying. Entrance replies `200`, or `502` if a later service fails, with header `X-Trace-Id`. A failed span send must not fail the request.

## Sample spans

| Trace, span | Parent | Service | Calls | Start, duration | Error |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `t1`, `g1` | `null` | entrance | 1 | 0, 100 | false |
| `t1`, `o1` | `g1` | order | 1 | 10, 80 | false |
| `t1`, `s1` | `o1` | storage | 0 | 20, 40 | false |
| `t2`, `g2` | `null` | entrance | 1 | 5, 60 | true |
| `t2`, `o2` | `g2` | order | 1 | 15, 45 | true |
| `t2`, `s2` | `o2` | storage | 0 | 25, 30 | true |

## Build and check

1. Arrive out of order. Send `s1`: `t1` is incomplete, `s1` is an orphan, and its depth is `null`. Send `g1` and `o1`. The order is `g1`, `o1`, `s1`, depths 0, 1, 2, duration 100, complete.
2. Keep traces apart. Send the `t2` spans at once. `t2` is complete, has an error, and lasts 60. `t1` still has three spans. Repeat `g1` (`200`), then change its duration to 90 (`409`). A duration of -1 gets `400`; trace `zz` gets `404`.
3. Find gaps. Copy `g1` and `o1` into trace `t3`: `missingChildren` is `o1`. Copy `g1` and `s1` into `t4`: `s1` is an orphan and `g1` is missing a child. Both are incomplete.
4. Run the demo. Send two requests together: get two IDs, each with a complete three-span trace. Stop storage: get `502`, and the trace has two spans, with the order span missing a child. Start storage, stop the trace API, and get `200`. Restart it: `t1` is unchanged.

## Hints

- Build the tree when reading, not when spans arrive.
- A service needs its own span ID before calling the next one.

## Extra challenge

Find which service spends the most time outside its child calls.
