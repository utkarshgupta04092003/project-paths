# 22. Clue Grid Word Puzzle

Build a word puzzle where four words form a square frame and each word must fit its clues. It gives players a calm logic challenge, and gives puzzle writers a tool that says whether a puzzle has one answer.

**Time:** about 7–11 hours

Before you start, you should know strings, lists, loops and how to handle clicks or key presses.

## What to build

- The board is the border of a 4 by 4 square. Word A is the top row and word B the bottom row, both read left to right. Word C is the left column and word D the right column, both read top to bottom. Corner cells belong to two words.
- Each slot has clues about positions (counted from 1) and letters. Only words from the list fit, and no word may be used twice.
- The player types a word into a slot. Reject a word that is not on the list, fails that slot's clues, is already used, or clashes at a corner with a word already placed. Say which rule failed. A rejected word changes nothing. Delete clears a slot; letters shared with another filled word stay.
- The puzzle is solved when all four slots are filled.
- A **solver** reports each slot's candidates after its own clues, and counts all complete solutions.
- A **narrow** button shows only the candidates that still have a matching partner at both corners, repeating until nothing more drops.
- Publish mode accepts a puzzle only if it has exactly one solution.

## Sample words and clues

```text
MINT MILD MIST MOSS TIDE TENT TART TOAD
DUNE DOVE DEER SEED SALT SNOW STEM REED
ROOT NEST NEWT WREN LEAF LAMP PLUM POND
```

| Slot | Starting clues |
| :--- | ---: |
| A | position 1 is M; no D |
| B | has A; no E |
| C | has S; no E |
| D | first letter equals last letter |

Extra clues, added one at a time: **E:** position 3 of A is S. **F:** D has no A.

## Build and check

1. Filter by clues only. A has MINT, MIST, MOSS. B has TART, TOAD, SALT, LAMP. C has MIST, MOSS, SALT, SNOW. D has TART, TENT.
2. Add narrowing. It leaves A: MINT, MIST. B: TART, SALT. C: MIST, MOSS. D: TART, TENT. The solver counts 5 solutions, so publish mode refuses the puzzle.
3. Add clue E: 2 solutions remain. Add clue F: exactly one remains, with A = MIST, B = SALT, C = MOSS, D = TENT.
4. Play the final puzzle. Place MOSS in A: accepted, because it passes A's clues. TENT in D is rejected, because its corner needs S. Delete A and place MIST. MIST in C is rejected as used. Place SALT in B and MOSS in C. TART in D is rejected by clue F. TENT solves the puzzle. New game empties all slots.

## Hints

- The solver can try slots one by one and step back when a corner clashes.
- A word that passes its clues may still lead to a dead end. The game does not have to warn the player.

## Extra challenge

Let puzzle writers enter their own clues, then suggest one extra clue that leaves a single solution.
