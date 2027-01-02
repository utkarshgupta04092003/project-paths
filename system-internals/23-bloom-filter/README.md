# 23. Bloom Filter

Build a small memory-saving checker that answers "have I seen this name?" with `no` or `maybe`. Programs use it to skip slow lookups for things that are certainly absent.

**Time:** about 6–9 hours

Before you start, you should know arrays, loops, the remainder (`mod`) operation and reading binary files.

## What to build

- A filter is M counters (8 to 65535) and K positions per word (1 to 10). It stores no words. `new NAME M K` makes an empty one.
- Words are 1–20 lowercase letters (`bad word` otherwise). Give letters the values a=1 to z=26. `h1` is the sum of the values. `h2` is the sum of each value times its place (first letter is place 1). Position number i, for i from 0 to K−1, is `(h1 + i × h2) mod M`. `pos WORD` prints them.
- `add` raises the counter at each position by 1. A position listed twice is raised twice.
- `has` prints `maybe` if all its positions are above 0, else `no`.
- `remove` prints `not present` if `has` would say `no`. Otherwise it lowers each listed position by 1, never below 0, and prints `removed`.
- Counters stop at 15. A counter at 15 is never raised or lowered again.
- `counters` prints `position:value` for nonzero counters, lowest position first.
- `union C A B` adds the counters of A and B, capped at 15. Different M or K prints `mismatch`.
- `save` writes `42 4C 4D 31`, M in 2 bytes (high byte first), K in 1 byte, then one byte per counter. `load` rejects a wrong start, wrong length or a counter above 15 with `bad file`.

## Sample words

Use M = 61 and K = 3.

```text
add: ann bob cat dev eli fay gus ivy
ask: max zoe tac blo bcs aqa
```

## Build and check

1. `pos ann` is `29 39 49` and `pos yr` is `43 43 43`. Add the eight words. `counters` shows 21 entries; only positions 15, 31 and 32 have value 2. Asking gives `no` for `max`, `zoe`, `tac`, and `maybe` for `blo`, `bcs`, `aqa`, although none was added.
2. From that state, `add ann`, then `remove ann`: `has ann` is `maybe`. Remove it again: `has ann` and `has blo` are `no`. A third `remove ann` is `not present`.
3. Rebuild step 1. `remove bcs` prints `removed`. Now `has cat` is `no`, although `cat` was added; `has fay` is still `maybe`. `remove max` is `not present`. Then `add yr` six times and `remove yr` six times: counter 43 is 15 and `has yr` is `maybe`.
4. Make filter A with `ann`, `bob` and filter B with `cat`, `ann`. Their union shows `19:1 24:1 28:1 29:2 32:1 34:1 39:2 49:2 57:1`. Its saved file is 68 bytes and starts `42 4C 4D 31 00 3D 03`. Loading it gives the same counters; cutting off the last byte gives `bad file`.

## Hints

- Write the position calculation once and use it everywhere.
- Step 3 shows a real danger. Which words is it safe to remove?

## Extra challenge

Replace `h1` and `h2` with a stronger hash. Add 1000 made-up words to filters of several sizes, ask 10000 words you never added, and compare the share of `maybe` answers.
