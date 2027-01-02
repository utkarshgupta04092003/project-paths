# 33. Game Agent from Experience

Build a small treasure game and an agent that learns to play it without being told the rules. It shows a made-up game club why a learner must sometimes try unfamiliar moves.

**Time:** about 12–16 hours

Before you start, you should know loops, maps, random numbers with a seed and taking the largest of several values.

## What to build

- Squares 0 to 4 form a line. Start at square 2 without a key. Moves are Left and Right.
- Entering square 1 gives the key, which you keep. Entering square 0 pays 1 and ends the game.
- Entering square 4 with the key pays 16 and ends. Without it, the move fails: you stay on square 3. All other rewards are 0.
- The agent sees only its state (square, key), the reward and whether the game ended. It must not read the game's rules.
- It keeps a value `Q` for each state and move, starting at 0. After each move: `Q = Q + 0.5 × (reward + 0.5 × best Q of the new state − Q)`. After an ending move, that best Q is 0. This is Q-learning.
- With chance `ε`, choose either move with equal chance; otherwise take the higher `Q`. Ties choose Left.
- Stop a game after 50 moves. A stop by limit is not an ending. Start the next game fresh, keeping `Q`.
- Save and reload the Q table.

## Sample data

A replay script forces these moves from the start: Left, Right, Right, Right. It collects the key, then opens the chest.

## Build and check

1. From zero, replay the script 3 times. The only non-zero values, writing (square, key) move, are: (3, yes) Right 14, (2, yes) Right 4, (1, yes) Right 0.5.
2. Start again with `ε = 0` for 100 games. Every game goes Left, Left and collects 1. Within 0.000001, (1, yes) Left is 1 and (2, no) Left is 0.5; all others are 0.
3. Start again with `ε = 1` for 5,000 games. Within 0.001, the Left/Right values are: (2, no) 2/0.5; (3, no) 1/0.5; (1, yes) 1/4; (2, yes) 2/8; (3, yes) 4/16.
4. Save, restart and play with `ε = 0`: Left, Right, Right, Right, collecting 16. Then try `ε = 0.1` from zero with ten seeds, and report how many runs find the chest within 500 games. Expect few or none: this agent rarely explores.

## Hints

- Put the game behind one `step(move)` function.
- Print each update for the first three games.
- Why does an early small reward hold a cautious agent back?

## Extra challenge

Start all values at 20 with `ε = 0`, and explain why this "optimistic start" makes the agent explore.
