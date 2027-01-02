# 17. Live Score Totals

Build a scoreboard for a quiz with numbered seats that answers totals for any block of seats while scores keep changing. It helps hosts show block results at once.

**Time:** about 8–12 hours

Before you start, you should know arrays, halving and binary numbers.

## What to build

- Seats run from 1 to N. A seat is blank or has a whole score from 0 to 1000.
- `set S V`, `add S D` (D may be negative) and `clear S` change one seat. `add` on a blank seat starts from 0. A result outside 0 to 1000 prints `bad score` and changes nothing.
- `total A B` adds seats A to B inclusive; blanks count 0. `scored A B` counts seats that are not blank.
- `reach T` (T is 1 or more) prints the first seat where the total of seats 1 to that seat is at least T, or `none`.
- A seat outside 1 to N, or A above B, prints `bad range`.
- Build a Fenwick tree or segment tree (both store totals of blocks of seats). Let L be the number of times N can be halved, rounding up, until it is 1, plus one. A change may update at most L stored totals for scores. `total` and `reach` may each read at most 4 × L.

## Sample seats

N is 16. A dash is a blank seat.

```text
seat:   1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
score:  5  0  7  -  3  3  9  -  4  6  0  8  -  2 10  1
```

## Build and check

1. Write the slow version with a plain loop. `total 1 16` is 58, `total 5 7` is 15, `scored 1 16` is 13, `scored 2 2` is 1 and `scored 4 4` is 0.
2. Add `reach`. `reach 12` is 3, `reach 13` is 5, `reach 27` is 7, `reach 28` is 9, `reach 58` is 16 and `reach 59` is `none`.
3. Build the tree. Run `add 4 6`, `set 7 1`, `clear 15`, `add 12 -8`, `add 2 -1`, `set 3 1001`. The last two are `bad score`. Now `total 1 16` is 38, `total 5 12` is 17, `scored 5 12` is 7, `scored 1 16` is 13, `reach 35` is 10 and `reach 36` is 14. Compare with the slow version over 100000 random commands.
4. Set N to 1048576 and give seat i the score i mod 10 (the remainder after dividing by 10). `total 1 1048576` is 4718586, `total 11 20` is 45, `reach 45` is 9 and `reach 46` is 11. After `set 1 1000`, the full total is 4719585. Each change updates at most 21 totals, and each query reads at most 84.

## Hints

- Which stored blocks contain seat 7? Only those can change.
- For `reach`, can you walk down from the largest block instead of trying seats one by one?

## Extra challenge

Add `bonus A B D`, which adds D to every non-blank seat in a block, capped at 1000.
