# 20. Parcel Level Builder

Make an editor for levels played in your Parcel Push Puzzle project.

**Time:** about 14–20 hours

Before you start, you should know grid data and serialization. Finish that project before starting this one.

## What to build

- Allow walls, player, parcel and goal.
- Require one player and equal positive parcel/goal counts.
- Validate dimensions and forbid placing tile entities on walls.
- Playtest a copy and preserve editor state.

## Sample fixture

Create a 6×4 map with boundary walls, player (1,1), parcel (2,1), goal (4,1). Try deleting the sole goal and drawing a wall over the parcel.

## Build and check

1. Save the valid map and reload with positions identical.
2. Delete the goal and get a validation error. Undo restores it.
3. Attempt the wall over the parcel and see no change to either tile.
4. Playtest with two right moves, return to the editor and see original positions.

## Hints

- Use the same format and validator in both editor and game loader.

## Extra challenge

Add a reachability warning for goals isolated behind permanent walls.
