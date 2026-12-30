# 14. Garden Card Relay

Build an original two-player card game played locally on one screen.

**Time:** about 8–12 hours

Before you start, you should know lists and state machines.

## What to build

- Allow plant cards to score their value and swap cards to trade hand cards.
- Swap uses a declared slot and scores zero.
- Draw after a turn if deck has cards.
- Finish after both hands and deck empty.

## Sample fixture

A starts with Plant2 and Swap; B with Plant3 and Plant1. Deck draws Plant4 then Plant5. A begins.

## Build and check

1. A plays Plant2, scores 2 and draws Plant4.
2. B plays Plant3, scores 3 and draws Plant5.
3. A plays Swap, trading its Plant4 for B's Plant1; scores remain 2 and 3. B's hand is Plant4,Plant5.
4. B plays Plant4, A plays Plant1, B plays Plant5. Finish with A=3 and B=12.

## Hints

- Write one transition for a full turn before adding a visual board.

## Extra challenge

Add a replay log showing action, score and draw.
