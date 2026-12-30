# 44. Event-Sourced Order Timeline

Build an order API that saves every change as an event (a fact that is never edited) and works out order status from those events. It helps support staff see how an order reached its current state.

**Time:** about 12–16 hours

Before you start, you should know how to build a JSON API, use database transactions (changes that succeed or fail together), and handle two writes to the same record.

## What to build

- `POST /orders/{orderId}/events` takes `eventId`, `type`, and `expectedVersion` (the number of events the sender believes the order has). Return `201` with `orderId`, `version`, and `status`.
- Allowed moves are: new order to `placed`, then `paid`, `packed`, `shipped`. A `placed` or `paid` order may also become `cancelled`. The status is the latest event type.
- Check in this order. Missing fields or an unknown type return `400`. An accepted `eventId` with the same order, type, and expected version returns `200` with the first response; with any difference it returns `409` `event_id_reused`. A wrong version returns `409` `version_conflict`. A move not allowed returns `409` `invalid_transition`. Failed requests save nothing.
- `GET /orders/{orderId}` returns `200` with `status` and `version`. With `?atVersion=N`, show the order as it was then. Return `400` if `N` is not a whole number above zero, and `404` if the order or version does not exist.
- `GET /orders?status=paid` returns `200` with `orderIds` in name order. It reads from a view (a saved summary table), not by replaying each time.
- `POST /rebuild` clears the view, replays all events, and returns `200` with `orders` and `events` counts.
- Keep events after a restart. Save each event and its view change together.

## Sample events

| Event ID | Order | Type | Expected version |
| :--- | ---: | ---: | ---: |
| `e1`–`e4` | `o1` | placed, paid, packed, shipped | 0, 1, 2, 3 |
| `e5`, `e6`, `e7` | `o2` | placed, paid, shipped | 0, 1, 2 |
| `e8` | `o2` | packed | 1 |
| `e9`, `e10`, `e11` | `o3` | placed, cancelled, paid | 0, 1, 2 |

## Build and check

1. Follow one order. Send `e1`–`e4` and read `o1` after each. Versions are 1–4, and each status matches the event just sent.
2. Refuse bad moves. Send `e5`–`e11` in order. `e7` and `e11` get `409` `invalid_transition`. `e8` gets `409` `version_conflict`. The others get `201`. `o2` is `paid` at version 2, and `o3` is `cancelled` at version 2.
3. Repeat and race. Resend `e2`: get `200`, `paid`, version 2. Send `e2` with type `packed`: get `409` `event_id_reused`. Read `o1` with `atVersion=2` for `paid`; 5 gives `404` and 0 gives `400`. At once, send `e12` (`packed`) and `e13` (`cancelled`) to `o2`, both expecting 2. One gets `201` with version 3; the other gets `409` `version_conflict`.
4. Rebuild. Record all three statuses: `shipped`, the winner from step 3, and `cancelled`. Delete the view rows by hand, then call `/rebuild`. Get 3 orders and 9 events, with the same statuses. Filtering by `shipped` returns only `o1`. Rebuild again, restart, and check that nothing changed.

## Hints

- Let storage itself refuse two events with the same order and version.
- Use the same status logic for live writes and for replay.

## Extra challenge

Save snapshots (stored states at a version) to shorten replay, and prove they give the same results.
