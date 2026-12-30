# 15. Comet Salvage Run

Build an arcade game where a salvage ship catches falling scrap, dodges comets and carries its cargo back to a dock. Players must decide when to stop collecting and save what they have.

**Time:** about 10–14 hours

Before you start, you should know game loops, moving objects and key input.

## What to build

- The field has columns 0–6 and rows 0–7, top to bottom. The ship stays on row 7, starting at column 3. The dock is column 0.
- One tick (fixed step) is 400 ms. Left and Right arrows choose the next tick's move of one column; the last key wins. The ship cannot leave the field.
- Each tick, in order: move the ship; move every object down one row; add this tick's new objects on row 0; take scrap and shield cells at the ship; apply a comet at the ship; bank cargo if at the dock; remove everything on row 7; check win or loss.
- The hold takes 3 pieces of scrap. More scrap is lost.
- You start with 2 shields. A cell adds 1, up to 3. A comet takes 1 and destroys all cargo.
- Banking adds the cargo values to the score and empties the hold. Win at a score of 15 or more. Lose at 0 shields.
- P pauses, R restarts. After win or loss, only Restart works.
- Test mode starts paused and reads keys by tick number.

## Sample level

Format: `tick column object`. `S3` is scrap worth 3, `C` a comet, `H` a shield cell.

```text
1 3 S2     2 4 S3     3 3 C      3 4 S4
4 4 S5     6 2 H      8 0 S3     9 3 C
10 1 S6    11 2 C     11 2 S4    15 1 S6
```

Run A keys (other ticks have none):

```text
9:R  12:L  13:L  14:L  15:L  16:L  17:R  18:R  19:L  20:L  22:R  23:L
```

## Build and check

1. Add falling objects. The first `S2` is on row 0 after tick 1 and reaches the ship on tick 8. Run A: after tick 10 the ship is at column 4, holding 2, 3 and 4.
2. Continue to tick 16. `S5` is lost on tick 11. The cell on tick 13 gives 3 shields. On tick 15 the `S3` is lost because the hold is full, then 9 is banked. On tick 16, Left keeps the ship at column 0.
3. Finish run A. On tick 17 you hold 6. On tick 18 you take `S4`, then the comet destroys both pieces: 2 shields, score 9. On tick 23 the score becomes exactly 15 and you win.
4. Restart and use no keys. Tick 8 takes `S2`, tick 10 leaves 1 shield and an empty hold, and tick 16 loses the game with score 0. Later ticks change nothing. Restart restores column 3, 2 shields, an empty hold and the full level.

## Hints

- Keep objects in one list, and build a new list each tick without those taken or gone.
- Draw smooth motion between rows, but judge hits only on ticks.

## Extra challenge

Add an endless mode that creates objects with a random number generator whose starting value you can set.
