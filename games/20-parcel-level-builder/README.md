# 20. Parcel Level Builder

Build an editor where players design levels for your Parcel Push Puzzle, test them and share them as text. A level can be published only after its maker has beaten it.

**Time:** about 14–20 hours

Before you start, you should know grid data, text files and undo history. Finish project 12 first.

## What to build

- **New** makes a map with border walls and floor inside. Use project 12's symbols. Click a cell with a tool: wall, erase, pad, parcel or player.
- Wall is rejected on a parcel or player. Erase makes plain floor. Pad and parcel cannot go on a wall; a parcel cannot go on the player. The player tool moves the only player, keeping pads, and cannot go on a wall or parcel.
- Ctrl+Z undoes and Ctrl+Y redoes. Rejected or unchanged clicks add no history. A new edit clears redo.
- Validate V1: width and height 4–10, rows equal. V2: known symbols. If either fails, stop. Otherwise list every other failure:
  - V3: the border is all walls
  - V4: exactly one player
  - V5: at least one parcel, and as many parcels as pads
  - V6: no parcel off a pad has walls on one side (left or right) and above or below
  - V7: with exactly one player, every non-wall cell is reachable by steps, ignoring parcels
  - V8: not already solved, with every parcel on a pad
- Playtest a copy of a valid map, with no move limit or stuck loss. Escape returns to the editor. Winning proves that exact map text. **Publish** needs a valid, proven map.
- **Import** replaces the map and clears history, unless V1 or V2 fails. **Export** copies the text. Save maps between visits.

## Sample data

Start with New 6×4. Cells are `(x,y)` from `(0,0)`. Use player `(1,1)`, parcel `(2,1)`, pad `(4,1)`.

```text
Import 1     Import 2     Import 3
#####        ######       ###
#PX.#        #P.X.#       #X#
#..##        #P...#       #P#
####         ##..##       ###
```

## Build and check

1. Make the sample map: rows `######`, `#PB.G#`, `#....#`, `######`. It is valid, but Publish is refused. Save and reload it unchanged.
2. Playtest Right, Right: solved. The editor still shows the starting positions, and Publish works.
3. Put a parcel on `(1,2)`: V5 and V6, unproven. Undo: proven again. Redo, then Undo. Wall on `(2,1)` is rejected. Erase `(4,1)`: only V5. Undo. Wall on `(3,1)`: V6. Also wall `(3,2)`: V6 and V7. Undo twice.
4. Import 1 reports V1 and Import 3 reports V1 for size; neither changes the map. Import 2 reports V3, V4 and V8. Ctrl+Z now does nothing.

## Hints

- Undo can simply store whole copies of a small map.
- One flood fill (visit neighbours, then their neighbours) covers V7.

## Extra challenge

Add a solver that searches moves and reports the shortest solution.
