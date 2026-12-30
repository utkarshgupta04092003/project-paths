# 11. Starlight Signal Puzzle

Build an original puzzle where players assign signals to observatories.

**Time:** about 5–8 hours

Before you start, you should know arrays and simple input.

## What to build

- Assign red, blue and gold once each to towers A,B,C.
- Reject duplicates.
- Require A to differ from gold and C to be blue.
- Give feedback for incomplete boards before checking final clues.

## Sample fixture

Board starts blank. Use solution A red, B gold, C blue. Also use A gold, B red, C blue as a complete incorrect board.

## Build and check

1. Assign red to A then try red on B: retain A and leave B empty.
2. Ask to check that board and see incomplete with two unfilled towers.
3. Submit the complete incorrect board and show the A clue failing, with no win.
4. Submit the solution: mark a win and stop further edits until reset.

## Hints

- Store clues as separate predicates so messages can identify a failed rule.

## Extra challenge

Add a second original puzzle whose clues can be toggled.
