# 25. CPU Cache Simulator

Build a simulator of the small, fast memory inside a processor. It helps programmers see why two loops doing the same work can run at very different speeds.

**Time:** about 11–16 hours

Before you start, you should know integer division, remainders and arrays.

## What to build

- Settings: line size B (bytes loaded together), S sets (groups of slots) and W ways (slots per set). Each is a power of two (`bad config` otherwise).
- The line number of an address is `address div B` (rounded down). Its set is `line mod S`. Addresses run from 0 to 1048575.
- `R address` and `W address` read and write. A miss fills a free slot, else replaces the set's least recently used line. Hits and fills make a line most recent.
- Policy `back`: writes load on a miss and mark the line dirty. Replacing a dirty line counts one writeback.
- Policy `through`: every write counts one memory write. A write miss loads nothing, and no line is dirty.
- Give each miss one kind. `cold`: the line was never loaded before. Otherwise `conflict` if a second "shadow" cache would hit, else `capacity`. The shadow has one set, S×W ways, the same policy, and receives every access.
- Print each result, then totals: hits, each miss kind, loads, writebacks and memory writes. `flush` writes back every dirty line and marks it clean.

## Sample trace

B = 4.

```text
R 0     R 1     W 16    R 0     R 17    R 4
W 5     R 32    R 0     R 8     R 12    R 20
R 4     W 18    R 35    R 0     W 9
```

Read it left to right, top to bottom.

## Build and check

1. S=4, W=1, `back`, first 7 accesses: cold, hit, cold, conflict, conflict, cold, hit. The fourth access causes one writeback.
2. All 17 accesses:

| Setting, policy `back` | Hits | Cold | Conflict | Capacity | Writebacks before flush |
| :--- | ---: | ---: | ---: | ---: | ---: |
| S=4, W=1 | 3 | 7 | 3 | 4 | 3 |
| S=2, W=2 | 4 | 7 | 1 | 5 | 3 |
| S=1, W=4 | 5 | 7 | 0 | 5 | 2 |

After `flush`, each has 4 writebacks.

3. S=4, W=1, `through`: 4 hits, 8 cold, 1 conflict, 4 capacity, 11 loads, 4 memory writes, 0 writebacks.
4. Generate reads of a 64×64 table of 4-byte numbers; the entry at row r, column c is at `(r×64 + c)×4`. Use B=16 and 64 lines. With W=1, reading row by row gives 1024 misses. Column by column gives 4096: 1024 cold and 3072 conflict. With S=1, W=64, columns give 1024 misses. With S=1, W=32, columns give 4096.

## Hints

- Write one cache object and create it twice: once for the real cache, once for the shadow.
- Store the whole line number in a slot. Real hardware stores less, but this is easier to check.

## Extra challenge

Add a second, larger cache level behind the first and report hits at each level.
