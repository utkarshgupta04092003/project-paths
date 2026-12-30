# 17. Ghost Lap Studio

Build a small racing game where the player drives against a "ghost", a see-through replay of their best lap. It gives players a reason to find a faster line.

**Time:** about 12–17 hours

Before you start, you should know grid movement, timed game loops, saving data and averaging two points.

## What to build

- One tick (fixed step) is 400 ms. The arrow key held or last pressed moves the car one cell; no key means wait. A wall blocks the car, but the tick still counts. R restarts the lap.
- Entering mud (`M`) makes the car skip the next tick.
- Enter checkpoints 1, 2 and 3 in that order, then `F`. Other entries do nothing. The lap time is the tick on which you finish.
- A lap not finished by the end of tick 30 fails.
- Medals: gold 20 ticks or less, silver 22 or less, bronze 30 or less.
- Save a lap only if it is strictly faster than the best. At each checkpoint, show the difference from the best lap.
- Record the position at tick 0, every even tick and the finish tick. The ghost moves in a straight line between these samples and stays on `F` after finishing.
- Test mode reads one letter per tick: `U D L R`, or `.` to wait.

## Sample track

Cells are `(x,y)` from the top left. `S` is the start, `#` a wall.

```text
##########
#S..1...M#
#.#####..#
#.######.#
#F#...##.#
#3..M..2.#
##########
```

Test laps:

```text
A: RRRRRRR.DDDDLLLL.LLLU
B: RRRRRRDRDDDLLLL.LLLU
C: DDDDU followed by 25 waits
```

## Build and check

1. Drive lap A. Checkpoints come at ticks 3, 13 and 20, and it finishes at 21 with silver. The car skips ticks 8 and 17. Save it.
2. Play A's ghost: at tick 7 it is at `(7.5,1)`, at tick 9 at `(8,2)`, and at tick 13 at `(7,5)`.
3. Drive lap B. Checkpoint differences are 0, -1 and -1. It finishes at 20 with gold and replaces A. Its ghost is at `(7.5,1.5)` at tick 7, `(7.25,1.25)` at time 6.5 ticks, and `(1.5,4.5)` at tick 19.
4. Run C: it passes `F` and `3` early, finishes no lap and fails at tick 30. B stays. Restart the app: B and its ghost are still there. Delete the saved data, save A, then drive `.` followed by B. It takes 21 ticks, the same as A, so A stays.

## Hints

- Store samples as a list of tick and position. Find the two around the current time.
- Save the track's name with the lap, so a ghost never plays on the wrong track.

## Extra challenge

Add a second track with its own medals and saved ghost.
