# 02. Snake

Build the classic game of a growing snake that must avoid walls and itself. It gives a player a quick test of planning and reflexes.

**Time:** about 6–9 hours

Before you start, you should know how to use lists and coordinates, read keys, and redraw a screen.

## What to build

- The board is 10 cells wide and 8 high. A cell is `(x,y)`: `x` runs 0–9 to the right, `y` runs 0–7 downwards.
- A new snake has its head at `(3,3)`, then body `(2,3)`, `(1,3)`, and moves right.
- The game moves in ticks (fixed steps) of 200 milliseconds, at any screen frame rate.
- Arrow keys queue up to two turns. Each tick uses one. Ignore a turn that repeats or reverses the direction before it.
- Eating food adds one segment at the tail in the same tick and scores 10. In normal play, new food appears on a random empty cell. A full board wins.
- Leaving the board or entering the body ends the game. The cell the tail leaves this tick is free. After the end, ticks change nothing until restart.
- Save the high score across restarts.
- Test mode starts paused, and **Step** runs one tick.

## Sample test data

Test mode shows these foods one at a time, in order, then no more:

```text
(5,3)  (5,1)  (2,1)
```

Tail test layout, with no food: head `(4,4)`, body `(4,5)`, `(5,5)`, `(5,4)`, moving up.

## Build and check

1. Start test mode with no high score. Step twice: head `(5,3)`, length 4, score 10. Press Up and step twice: head `(5,1)`, length 5, score 20. Press Left and step three times: head `(2,1)`, length 6, score 30.
2. Press Down and step once. Press Right and step once. Press Up and step once: the head would enter `(3,1)`, so the game ends. More steps change nothing. High score is 30.
3. Restart and step without keys. The head reaches `(9,3)` on tick 6, and tick 7 ends the game with score 10; high score stays 30. Restart, press Left, and step: head `(4,3)`. Restart, press Up then Left before stepping, then step twice: heads `(3,2)`, then `(2,2)`.
4. Load the tail layout, press Right, and step. The snake lives, with head `(5,4)`. Restart the app: high score is 30. Play a normal game, turning in loops to stay alive. In 5 seconds it moves about 25 cells, whether you draw 20 or 60 times a second.

## Hints

- Add the new head first, then decide whether to remove the tail.
- Keep game updates separate from drawing. Count elapsed time and run one tick per 200 milliseconds.

## Extra challenge

Add a level with fixed inner walls.
