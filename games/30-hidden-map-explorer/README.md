# 30. Hidden Map Explorer

Build an exploring game where the player sees only what a small lantern reaches, and remembers the rest. It creates suspense, and shows how games separate truth from what a player knows.

**Time:** about 12–17 hours

Before you start, you should know grid movement, coordinates and basic straight-line geometry.

## What to build

- Each cell is **unseen** (black), **remembered** (dim) or **visible** (bright).
- A cell is visible if `|dx| + |dy|` from the player is at most 4 and the straight line between the two cell centres does not pass through the inside of a wall or closed door square. Touching a corner or edge does not block. To keep rounding from deciding, a line less than 0.000001 inside a square only touches it. The target square itself never blocks.
- A remembered cell shows what it held when last seen, even if that is no longer true.
- Arrows move. Walls, closed doors and edges block. O opens or closes a door directly beside you.
- A moth flies between two cells. After each accepted action it moves to the other one; then sight updates. Rejected actions change nothing. The moth never blocks you.
- Reaching the star wins. R restarts and forgets the map. Save and load keep the memory.
- A test view shows true map and player memory side by side.

## Sample map

`(x,y)` starts at the top left. `@` player, `D` closed door, `m` moth, `*` star. The moth alternates between `(6,2)` and `(6,3)`.

```text
. . . . # . . .
. . . . # . . .
@ . . . D . m .
. . # . # . . .
. . . . # . . *
```

## Build and check

1. At the start, the door `(4,2)` and cell `(2,4)` are visible; that second line only touches a wall corner. Cells `(3,3)` and `(5,2)` are unseen.
2. Press Right three times, then O. You stand at `(3,2)`. The moth is visible at `(6,2)`. Cell `(6,3)` is visible, on a line touching a wall corner, and is empty.
3. Press Left: at `(2,2)`, `(6,2)` is visible and empty. `(6,3)` is remembered as empty although the moth is there. Press Left again: `(6,2)` is remembered as empty although the moth has returned.
4. Press O: rejected, and the moth stays. Press Right twice: the moth is seen at `(6,2)`. Press O to close the door. The memory still shows a moth at `(6,2)`, although it is now at `(6,3)`. Save, reload and compare. R turns everything beyond the door unseen.

## Hints

- Store the true map and the memory as two separate grids.
- Doubling all coordinates keeps corner tests in whole numbers.

## Extra challenge

Add a second lantern lying on the floor that lights cells around it when you can see them.
