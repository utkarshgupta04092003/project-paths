# 13. Rhythm Window Game

Build a three-lane tapping game where the player hits falling notes on time. It gives a quick test of timing, and works with or without sound.

**Time:** about 8–12 hours

Before you start, you should know how to run a game loop, read key presses and measure elapsed time.

## What to build

- Notes fall in three lanes toward a hit line. Keys J, K and L tap lanes 1, 2 and 3. Space starts and R restarts.
- Use a monotonic clock (one that never jumps backwards), in milliseconds from the start. Judge a tap by its own time, not by the frame that draws it.
- A tap takes the earliest unjudged note in its lane that is at most 100 ms away. A distance of 40 ms or less is **perfect**; otherwise it is **good**. A tap with no such note is ignored.
- A note still unjudged 101 ms after its time is a **miss**. Each note is judged once.
- **Combo** counts hits in a row; a miss resets it. Perfect scores 100 and good scores 50. Double the points when the combo, counting this hit, is 4 or more.
- Health starts at 5, with a maximum of 6. Perfect adds 1, a miss takes 2. At 0 or below the player loses at once, and nothing else is judged. Judging every note with health left wins.
- Test mode takes a list of `(time, lane)` taps and advances a fake clock. Handle misses and taps in time order.

## Sample chart

Each entry is `time/lane`.

```text
1000/1  1500/2  2000/3  2500/1  3000/2  3000/3
3500/1  3600/1  4500/2  5000/3  5500/1  6000/2
```

Test taps for run A:

```text
960/1   1541/2  1900/3  2601/1  3000/2  3000/3  3560/1
3620/1  4500/3  5000/3  5040/3  5500/1  6100/2
```

## Build and check

1. Judge single taps with a fake clock. The first three run A taps give perfect (exactly 40 early), good (41 late) and good (exactly 100 early). Score is 200, health 6.
2. Continue to 3620. Note 2500 is a miss at 2601, and the tap at 2601 is ignored; health is 4. Both notes at 3000 are perfect. The tap at 3560 takes note 3500 as good, although note 3600 is closer. The tap at 3620 is perfect with double points. Score 650, combo 4, health 6.
3. Finish run A. Ignore `4500/3` and `5040/3`. The result is a win: 6 perfect, 4 good, 2 misses, score 900, best combo 4, health 6.
4. Restart and tap nothing. Misses happen at 1101, 1601 and 2101. The game is lost at 2101 with 3 misses. Later taps do nothing. Restart and replay run A with frames of 16 ms, then 1000 ms: results match step 3.

## Hints

- Draw a note's position from the current time and its note time. Do not move it by a fixed amount per frame.
- Store a state for each note: waiting, perfect, good or miss.
- A metronome click you make yourself is enough for sound.

## Extra challenge

Add a calibration screen that measures the player's average delay and subtracts it from each tap.
