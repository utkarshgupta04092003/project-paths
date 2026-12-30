# 19. Garden Squad Tactics

Create an original turn-based game where gardeners water trees across a tiled garden.

**Time:** about 13–18 hours

Before you start, you should know grid movement and state machines.

## What to build

- Give each gardener two points on turn start.
- A neighboring step costs one, watering a tree from an orthogonally adjacent tile costs one.
- Walls block steps.
- The same tree may be watered at most once per round.

## Sample fixture

Board 5×4, gardener A=(1,1), B=(1,2), wall=(2,2), tree=(3,1). Coordinates start at zero. Trees need two rounds of water to bloom.

## Build and check

1. Move A to (2,1) and water the tree, ending A's available points at zero.
2. Try to move B into (2,2): reject it and leave B with two points.
3. Start next round and water with A: tree blooms and A has one point left.
4. Try to water again in that round and confirm the bloom state and point total do not change.

## Hints

- Separate rule validation from action application.

## Extra challenge

Add a second tree and a scoring target that requires planning both turns.
