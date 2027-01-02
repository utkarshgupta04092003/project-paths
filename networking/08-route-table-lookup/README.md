# 08. Route Table Lookup

Build the part of a router that decides where each packet goes next. It helps explain why traffic takes an unexpected path.

**Time:** about 8–12 hours

Before you start, you should know IPv4 addresses, prefixes (project 02) and trees.

## What to build

A **route** says how to reach a range of addresses. An **interface** is a network port of the router, and a **gateway** is the next router.

- `add PREFIX dev IF metric M` (directly connected), `add PREFIX via GATEWAY metric M`, or `add PREFIX blackhole` (discard, metric 0).
- A prefix with bits set after its length prints `bad prefix`.
- Adding the same prefix and same target changes only the metric; the route keeps its place in order. `del PREFIX` removes all its routes, or prints `no such route`.
- `down IF` and `up IF` change an interface. A `dev` route is usable only while its interface is up. A `via` route is usable only if a usable `dev` route covers its gateway (longest one wins).
- `lookup ADDRESS` picks, among usable covering routes: longest prefix, then lowest metric, then earliest added.
- Print `IF direct (PREFIX)`, `IF via GATEWAY (PREFIX)`, `drop (PREFIX)` or `unreachable`.
- Search with a binary **trie** (a tree that branches on one address bit per level).

## Sample routes

Interfaces `eth0`, `eth1` and `wg0` start up.

```text
add 10.0.0.0/24 dev eth0 metric 0
add 192.0.2.0/24 dev eth1 metric 0
add 0.0.0.0/0 via 10.0.0.1 metric 100
add 0.0.0.0/0 via 192.0.2.1 metric 200
add 10.20.0.0/16 via 10.0.0.2 metric 10
add 10.20.30.0/24 via 192.0.2.2 metric 10
add 10.20.30.128/25 via 10.0.0.3 metric 10
add 10.20.30.200/32 blackhole
add 198.51.100.0/24 via 10.0.0.4 metric 20
add 198.51.100.0/24 via 192.0.2.4 metric 20
add 198.51.100.64/26 dev wg0 metric 5
add 203.0.113.0/24 via 172.16.0.1 metric 1
add 10.0.0.0/8 blackhole
add 10.20.30.5/24 dev eth0 metric 0
```

## Build and check

1. The last line is `bad prefix`. Lookups: `10.0.0.9` is `eth0 direct`; `10.20.30.4` and `10.20.30.127` are `eth1 via 192.0.2.2`; `10.20.30.129` is `eth0 via 10.0.0.3`; `10.20.30.200` is `drop`; `10.20.31.1` is `eth0 via 10.0.0.2`.
2. `10.21.0.1` is `drop (10.0.0.0/8)`. `198.51.100.5` is `eth0 via 10.0.0.4`, `198.51.100.70` is `wg0 direct`, and `203.0.113.9` is `eth0 via 10.0.0.1 (0.0.0.0/0)`.
3. `down eth0`: `10.0.0.9` and `10.20.31.1` drop; `10.20.30.129` uses `192.0.2.2`; `198.51.100.5` uses `192.0.2.4`; `203.0.113.9` uses `192.0.2.1`. Then `down wg0`: `198.51.100.70` uses `192.0.2.4`. Then `down eth1`: `198.51.100.5` is `unreachable`, `10.20.30.4` drops.
4. Bring all up. `del 10.0.0.0/8`: `10.21.0.1` uses `10.0.0.1`. Re-add `198.51.100.0/24 via 192.0.2.4` with metric 19: `.5` uses it. With metric 20 again: `.5` returns to `10.0.0.4`. Add `203.0.113.0/24 via 192.0.2.9 metric 9`: `203.0.113.9` uses it. `del 10.20.99.0/24`: `no such route`. Finally, compare the trie with a plain scan on 1000 seeded random routes and lookups; one walk down the trie visits at most 33 nodes (each gateway check is another walk).

## Hints

- While walking the trie, remember every match. The longest may be unusable.

## Extra challenge

Let a gateway be reached through another `via` route, and detect loops.
