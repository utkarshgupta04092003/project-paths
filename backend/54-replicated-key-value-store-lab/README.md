# 54. Replicated Key-Value Store Lab

Build a key-value store (named values) with three copies. It helps you see how a service can keep working when one copy is offline, and why it sometimes must refuse a request.

**Time:** about 16–24 hours

Before you start, you should know how to run several server processes, call one server from another with a time limit, and save data to disk.

## What to build

- Run nodes `n1`, `n2`, and `n3`, each with its own saved data. A majority means at least two nodes.
- `PUT /kv/{key}` works on any node. It takes a non-empty `value` and `expectedVersion`. A missing key has version 0. If a majority saves the change, return `200` with the new `version` (old plus 1) and `copies`, the number that saved it.
- Return `409` with the current `version` if `expectedVersion` differs from the newest version in a majority. Return `400` for bad input. Return `503` (unavailable) if the node cannot reach a majority; then no node saves it.
- `GET /kv/{key}` returns `200` with the newest `value` and `version` from a majority, `404` if missing, or `503`. `GET /local/{key}` returns this node's own copy with `200`, or `404`.
- `POST /admin/sync` makes a node fetch newer values from reachable peers and returns `200`. Nodes do not sync on their own.
- `PUT /admin/peers` takes `reachable`, a list of node names, to simulate a broken network. All peers are reachable after a restart. Set both sides of a break.
- A node handles its writes one at a time. You need not handle writes arriving at two nodes at once.

## Sample writes

All use key `color`.

| Value | Expected version | Send to |
| :--- | ---: | ---: |
| Blue | 0 | n1 |
| Green | 1 | n1 |
| Red | 2 | n3 |
| Yellow | 2 | n1 |
| Pink and Gray | 3 | n1 |

## Build and check

1. Replicate. Write Blue: `200`, version 1, 3 copies. Each local read shows Blue.
2. Lose a node. Stop `n3` and write Green: version 2, 2 copies. A read on `n2` shows Green. Restart `n3`; its local value is still Blue. Sync it, and it shows Green, version 2.
3. Split the network. Put `n1` and `n2` on one side, `n3` alone. Writing Red on `n3` returns `503`, as does reading there. Writing Yellow on `n1` gives version 3, 2 copies. `n3` still holds Green locally. Reconnect. A read on `n3` returns Yellow. Writing Red with expected version 2 returns `409` with version 3. After sync, its local value is Yellow.
4. Race and isolate. Send Pink and Gray at the same time: one gets `200` with version 4, one `409`. Stop `n2` and `n3`. Writes and normal reads on `n1` return `503`, but its local read shows the winner. Restart all three; `n2` reads the winner, version 4.

## Hints

- Check which peers you can reach before changing your own copy.
- Why do any two majorities of three nodes share a node?
- A timeout does not prove the other node did nothing. Write down what your design assumes.

## Extra challenge

Handle two writes with the same expected version arriving at different nodes. At most one may succeed.
