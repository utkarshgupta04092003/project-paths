# 26. Accessible Reorder List

Build a delivery round planner whose stops can be reordered without dragging. It helps people who use a screen reader or cannot make precise gestures.

**Time:** about 8–12 hours

Before you start, you should know how to show a list, save its order and label controls for a screen reader (software that reads the screen aloud).

## What to build

- Each row offers **Move up**, **Move down**, **Move to top**, **Move to bottom** and **Move to position**, as screen reader custom actions and from a visible menu. Dragging is an extra way.
- A **pinned** stop keeps its position number and cannot move. Other stops fill the remaining places and pass over pinned ones. Moving up swaps with the nearest movable stop above; top and bottom mean the first and last movable places.
- Do not offer actions that would change nothing. Move to position accepts 1 to the list length, otherwise say `Choose 1 to 9.` A pinned target says `Position 5 is pinned.` Your current position does nothing.
- After a move, keep focus on the moved stop and announce, for example, `Cedar, position 3 of 9.` Dropping a dragged row on a place follows the Move to position rules.
- **Undo** reverses order changes one at a time, announcing `Undone.` and then the stop's new position. Pinning or unpinning clears the undo history.
- Order and pins survive restarts. A test screen logs announcements and lists each row's actions.

## Sample round

| Position | Stop | Pinned |
| :--- | ---: | ---: |
| 1 | Depot | yes |
| 2 | Ash | no |
| 3 | Birch | no |
| 4 | Cedar | no |
| 5 | School | yes |
| 6 | Elm | no |
| 7 | Fir | no |
| 8 | Gum | no |
| 9 | Hazel | no |

## Build and check

1. Ash has no Move up; Hazel has no Move down. Move Cedar up, then Elm up. Announcements: `Cedar, position 3 of 9.` and `Elm, position 4 of 9.` Order: Depot, Ash, Cedar, Elm, School, Birch, Fir, Gum, Hazel.
2. Move Ash to bottom, then Hazel to top. Order: Depot, Hazel, Cedar, Elm, School, Birch, Fir, Gum, Ash.
3. Move Cedar to position 7: Depot, Hazel, Elm, Birch, School, Fir, Cedar, Gum, Ash. Try positions 5, 10 and 7 for Cedar: a pinned message, a range message, then nothing. Undo twice: `Undone. Cedar, position 3 of 9.` then `Undone. Hazel, position 8 of 9.` Order: Depot, Cedar, Elm, Birch, School, Fir, Gum, Hazel, Ash.
4. Unpin School. Move Fir up: `Fir, position 5 of 9.` Drag Ash to position 2: Depot, Ash, Cedar, Elm, Birch, Fir, School, Gum, Hazel. Restart: same order. Then try the actions with your platform's screen reader or accessibility inspector, and check focus stays with the moved stop.

If your simulator has no screen reader, the inspector and your action log are enough; hearing it on a real phone is optional.

## Hints

- Remove the pinned stops, reorder what is left, then put the pinned ones back.
- Give each row a stable ID, so focus can follow it.

## Extra challenge

Let the rider select several stops and move them together, keeping their order.
