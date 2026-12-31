# 18. Deterministic Replay Lab

Build a firefly catching game that records every run, plus a tool that replays it and finds where a rule change first alters the result. Game developers use this to catch accidental changes.

**Time:** about 10–15 hours

Before you start, you should know how to store state, read and write text files, and write functions that do not depend on the screen.

## What to build

- The meadow has cells 0–6. The player starts at 3 with 10 energy and an empty jar. Each turn (tick) is one key: Left, Right, Space (catch) or W (wait). Movement stops at the ends.
- Random draws use `s = (s × 21 + 5) mod 64`, starting from the seed (the starting value). Each draw updates `s`, and the firefly goes to cell `s mod 7`. Draw the first firefly before tick 1.
- Each tick, apply the key. A catch on the firefly's cell adds 1 to the jar and 4 energy (maximum 12), draws a new firefly and sets its age to 0. Otherwise the age rises by 1; at age 4 it flies away: draw again and set age 0. Then take 1 energy.
- Three fireflies win. Otherwise, 0 energy loses. N starts a new run.
- A log holds a rules version, the seed and lines of `tick key`. Reject the whole log before replaying if the version is unknown, ticks are not 1, 2, 3 and so on, a key is unknown, or input follows the end.
- Save a snapshot after every tick: position, energy, jar, firefly, age, `s`. Replay reports the first differing tick and field, in that order.

## Sample log

Version 1, seed 1. `C` means catch. One entry is one line.

```text
1 R   2 R   3 C   4 L   5 C
6 L   7 L   8 L   9 W   10 C
```

## Build and check

1. Write the rules. The first draw gives `s=26`, firefly 5. After tick 3 the snapshot is `5,11,1,4,0,39`. After tick 5 it is `4,11,2,0,0,56`. After tick 9, the firefly flies away: `1,7,2,1,0,29`. Tick 10 wins with `1,10,3,3,0,38`.
2. Save the log and snapshots, then replay: no difference. A log of ten `W` keys loses at tick 10 with `3,0,0,0,2,56`.
3. Replay version 1 under each changed rule. Catch energy 3 differs at tick 3, energy (10, not 11). Flying away at age 3 differs at tick 8, firefly (1, not 0), yet the final snapshot is identical. Taking energy before the key differs at tick 5, energy (12, not 11).
4. Remove the line for tick 2: rejected. Repeat tick 4: rejected. Add `11 W` after the winning tick: rejected. A rejected log changes no game state. New run resets everything.

## Hints

- Make one function that takes a state and a key and returns the next state.
- Keep the changed rules as settings passed to that function.

## Extra challenge

Add a viewer that steps forward and backward through two runs side by side.
