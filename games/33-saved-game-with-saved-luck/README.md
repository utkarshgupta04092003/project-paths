# 33. Saved Game with Saved Luck

Build a diving game whose saves keep the random numbers too, so reloading cannot change your luck. Players can stop safely, and updates can still read old saves.

**Time:** about 12–18 hours

Before you start, you should know how to read and write files, split text into fields and write a random number formula as a function.

## What to build

- You start turn 0 with air 10, bag 0, bank 0. The player enters a seed (starting number) from 0 to 100.
- **Dive** sets `s = (s × 13 + 7) mod 101`, then `roll = (s mod 6) + 1`. Roll 1: lose the bag and 2 air. Rolls 2–3: bag +1. Rolls 4–5: bag +3. Roll 6: air +2, up to 10. Then every dive costs 1 air.
- **Surface** adds the bag to the bank, empties it and refills air. It draws no number.
- Each action is one turn. Bank 15 or more wins. Air 0 or less, or 20 turns without winning, loses.
- A version 2 save has these lines: `SAVE 2`, `turn=`, `air=`, `bag=`, `bank=`, `rng=`, `check=`. `rng` is the current `s`. `check = (turn + 2×air + 3×bag + 4×bank + 5×rng) mod 997`.
- A version 1 save has `SAVE 1`, `seed=`, `turn=`, `air=`, `bag=`, `draws=`. Rebuild `s` by applying the formula `draws` times; bank is 0.
- Reject unknown versions, missing, repeated or extra fields, non-whole numbers, air outside 1–10, `rng` outside 0–100, other negatives or a wrong check. Keep the current game.
- Offer three save slots. Write a temporary file first, then replace the slot, so a failed write keeps the old save.

## Sample game and old save

Use seed 5. The old save:

```text
SAVE 1
seed=5
turn=2
air=6
bag=3
draws=2
```

## Build and check

1. Dive three times: rolls 1, 5, 4. Air is 5, bag 6. Save: `rng=45`, `check=256`.
2. Dive twice: rolls 4, 4; air 3, bag 12. Load the save and repeat: the same result. Load again, surface, then dive: still roll 4.
3. From the end of step 2's two dives, surface (bank 12), dive, dive (rolls 2, 4), surface: you win with bank 16.
4. Load the old save and dive: roll 4, air 5, bag 6. Edit the version 2 save to `bank=10`: rejected. With `check=296` too, it loads. `SAVE 3` is rejected. Force a failure before replacement: the old slot still loads.

## Hints

- Keep the random state inside the game state, not in a hidden library.
- Parse into a new state and swap it in only after every check.

## Extra challenge

Add a version 3 field and convert both older formats to it.
