# 12. Parcel Push Puzzle

Make a warehouse puzzle where the player pushes a parcel onto a marked loading pad.

**Time:** about 7–11 hours

Before you start, you should know coordinate grids and input.

## What to build

- Move one cell per turn.
- Push one parcel only if its destination is free.
- Record successful moves.
- Undo restores all moved pieces and the win indicator.
- Use your own tiles.

## Sample fixture

Use a 6×4 board, zero-indexed, with boundary walls. Start player (1,1), parcel (2,1), goal (4,1) and interior wall (3,2).

## Build and check

1. Move right: player (2,1), parcel (3,1), still playing.
2. Move right: player (3,1), parcel (4,1), won.
3. Undo once: player (2,1), parcel (3,1), still playing.
4. Move down to (2,2) then press right into the wall: position and history count stay unchanged.

## Hints

- Record state deltas after validation.

## Extra challenge

Add two parcel types with matching goal pads.
