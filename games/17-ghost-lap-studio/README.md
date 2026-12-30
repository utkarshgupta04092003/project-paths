# 17. Ghost Lap Studio

Make a lap challenge with an original track and a replay of the player's best lap.

**Time:** about 12–17 hours

Before you start, you should know elapsed time, checkpoints and interpolation.

## What to build

- Require checkpoints in sequence.
- Use recorded simulation time.
- Replace best data only for a faster valid lap.
- Interpolate ghost position between recorded samples.

## Sample fixture

Lap A has checkpoints 1,2,3 at 3,6,9 seconds and finishes at 12. Its ghost at times 2 and 4 is x=6 and x=10. Lap B finishes at 10 after order 1,3,2. Lap C finishes at 11 and passes 1,2,3.

## Build and check

1. Accept lap A and save its 12-second best.
2. Play back A at second 3 and compute x=8.
3. Reject B and retain A as best.
4. Accept C and make its 11-second data the active ghost, including after restart.

## Hints

- Store checkpoints and replay samples as different lists.

## Extra challenge

Add ghost visibility settings without changing the recorded inputs.
