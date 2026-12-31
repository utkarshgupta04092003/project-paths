# 01. Memory Card Match

Build a card game where the player turns over two cards at a time to find pairs. It helps anyone train their memory in a short break.

**Time:** about 4–7 hours

Before you start, you should know how to use lists, react to a click or key press, and save a small value.

## What to build

- Show 16 face-down cards in a 4 by 4 grid, holding eight pairs of letters or your own simple shapes. A new game shuffles them.
- Choosing a face-down card turns it up. After the second card, add one move. A match stays up. Otherwise both turn down after 1 second.
- While two unmatched cards are up, ignore other choices. Choosing a face-up card does nothing.
- The clock starts at the first card and stops at the last pair. Show moves and whole seconds, rounded down.
- Save the best result: fewest moves, then shortest time in whole seconds. An equal result changes nothing. It survives a restart.
- Cards work by click or tap, and by arrow keys and Enter.
- Test mode uses the layout below. Its clock moves only when you press **Step**, which adds 100 milliseconds (one tick).

## Sample layout

Positions are numbered 1–16, left to right, top to bottom.

| Row (positions) | Col 1 | Col 2 | Col 3 | Col 4 |
| :--- | ---: | ---: | ---: | ---: |
| 1 (1–4) | A | B | C | D |
| 2 (5–8) | E | F | G | H |
| 3 (9–12) | C | A | E | B |
| 4 (13–16) | H | D | F | G |

## Build and check

1. Load test mode with no saved best. All cards are down, with 0 moves. Choose 1, then 10. Both A cards stay up and moves is 1. Choose 1 again. Nothing changes.
2. Choose 2, then 2 again: one B is up and moves is still 1. Choose 3: moves is 2. Choose 4: it is ignored. Step 9 times and both cards are still up. Step once more and both turn down.
3. Match the pairs 2–12, 3–9, 4–14, 5–11, 6–15, 7–16, and 8–13. You win with 9 moves and 1 second, saved as best.
4. Restart the app: the best is still there. Solve a new test game with no mistakes and no steps: best becomes 8 moves, 0 seconds. Play again with one mismatch (9 moves): best does not change. Then start two normal games and check that each has every symbol exactly twice.

## Hints

- Keep each card's state: down, up, or matched.
- Let game time drive the turn-back, not a separate timer.
- For a fair shuffle, swap each position with a random one that is not yet fixed.

## Extra challenge

Add a two-player mode where a match earns a point and another turn.
