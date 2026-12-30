# 15. Comet Salvage Run

Make an original arcade game about collecting space debris with a salvage craft.

**Time:** about 10–14 hours

Before you start, you should know game loops and moving objects.

## What to build

- Spawn fixture debris at fixed ticks.
- Award each item at most once.
- Process pickups before hazards each tick.
- Retain score after the run ends.
- Ignore new input in terminal state.

## Sample fixture

Use a headless collision fixture. Tick 1 contacts scrap S1 worth 2 twice; tick 2 contacts S2 worth 3 and hazard H1; tick 3 offers S3 worth 5. Start with one shield point.

## Build and check

1. Advance tick 1 and confirm score 2 and S1 removed.
2. Advance tick 2 and see score 5, zero shield and ended.
3. Advance tick 3 and verify the state and score remain unchanged.
4. Restart and confirm score 0, shield 1 and fixture tick reset.

## Hints

- Deduplicate contact events by entity ID within the tick.

## Extra challenge

Add a two-shield mode and account for simultaneous hazards.
