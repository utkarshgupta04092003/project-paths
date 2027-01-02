# 25. One-Button Obstacle Course

Build a running game that needs only one button, chosen by the player. It suits people who find many keys or fast key combinations hard to use.

**Time:** about 9–13 hours

Before you start, you should know a fixed-step game loop (the game advances in equal time steps), input events and saving settings.

## What to build

- The runner starts at `x = 0` and moves 1 unit each tick. A press is read on the next tick's move.
- A press read while on the ground makes that move and the next 3 airborne. A press read during the jump's fourth move is remembered and starts a new jump on the following move. Other presses in the air are ignored.
- A spike or gap cell crashes a grounded runner. A low bar crashes an airborne runner. A star is collected only while airborne.
- A crash returns the runner to the last flag passed (or the start), on the ground. Stars collected after that flag return. Count the tries, starting at 1.
- Reaching the finish shows tries and stars. Restart clears both.
- The player can set the button to any key, mouse button or touch. Escape cancels rebinding. Holding the button counts as one press. The choice survives a restart.
- A speed setting of 50% or 100% changes only the real time between ticks. The game pauses when its window loses focus.
- Test mode takes the moves on which presses are read. "Press at 3" means the press is read on the move onto `x = 3`.

## Sample course

| Item | x positions |
| :--- | ---: |
| Spike | 5, 9, 23, 26 |
| Gap | 14, 15, 16 |
| Low bar | 19 |
| Star | 10, 24 |
| Flag | 20 |
| Finish | 30 |

## Build and check

1. With no presses, the runner crashes at 5 and returns to 0 with 2 tries. Restart, press at 3: it passes 5 and then crashes at 9.
2. Press at 3, 8, 13, 22 and 25. The runner is airborne at 3–6, 8–11, 13–16, 22–25 and 26–29. It finishes with 1 try and 2 stars.
3. Restart. Press at 3, 8 and 12: crash at 16. Restart. Press at 3, 8 and 14: the gap is passed. Restart. Press at 3, 8, 13 and 18: crash on the bar at 19.
4. Restart. Press at 3, 8, 13, 22 and 24. Press 24 is ignored, so the runner crashes at 26 and returns to 20 with 2 tries and 1 star. Then press at 22 and 25: finish with 2 tries and 2 stars. Rebind the button, change speed, and repeat step 2 with the same result.

## Hints

- Keep the jump as a small number: airborne positions left.
- Turn every input device into the same "press" event before the rules see it.

## Extra challenge

Add a practice mode that shows where the last crash happened and the latest safe press before it.
