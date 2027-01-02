# 27. Swipe Action List

Build a mail-style list where taps, scrolling, swipes and long presses do not fight each other. It helps someone tidy messages without opening or deleting one by accident.

**Time:** about 10–15 hours

Before you start, you should know how to receive raw touch positions, show a scrolling list and animate a row.

## What to build

- Show items 1–12. The screen is 360 units wide and 640 high; rows are 80. Scroll **offset** runs from 0 to list height minus 640, with no gliding. x grows rightward, y downward. Measure movement from where the finger landed.
- Ignore touches starting with x below 20 or above 340; those edges belong to system gestures.
- A gesture is undecided until x or y has moved more than 10. Then lock it: horizontal if the x distance is larger, otherwise vertical. Vertical sets offset to its starting value minus the y movement.
- A horizontal swipe moves the row. Its position is its starting position plus x movement, kept between −300 and 0. Open rows start at −120.
- On lift after a horizontal swipe, apply the first that fits: at −240 or less, archive it (with Undo); speed from the last two points of −0.5 units/ms or less opens, +0.5 or more closes; −60 or less opens; otherwise close. Open means −120, showing Archive and Delete buttons.
- While undecided, lifting is a **tap** (opens the item); holding 500 ms starts **selection mode**, which selects it, disables swipes and ends with Back.
- Only one row is open. Touching another closes it at once; that touch may still scroll or swipe, but its tap does nothing else. Tapping the open row closes it. A cancelled touch (such as a phone call) restores the row as before.

## Sample gestures

Points are `x,y@ms`. The finger lifts at the last time.

| Gesture | Points |
| :--- | ---: |
| A | 300,40@0 → 292,40@100 |
| B | 300,40@0 → 260,44@200 → 250,46@400 |
| C | 300,120@0 → 270,120@100 → 240,121@400 |
| D | 300,200@0 → 300,150@100 → 298,80@300 |
| E | 200,400@0 → 185,385@100 → 150,385@200 |
| F | 300,200@0 → 280,200@100 → 250,200@150 |
| G | tap at 100,40 |
| H | 340,200@0 → 100,200@200 → 90,200@400 |
| I | 12,300@0 → 200,300@200 |
| J | 200,40@0 → 200,40@600 |

## Build and check

1. From offset 0: A opens item 1 (go back). B leaves all rows closed. C opens row 2.
2. D closes row 2 and scrolls to 120. E is a tie, so vertical: offset 135.
3. F opens row 5 by speed. G only closes it. H archives item 5, leaving 11 rows at offset 135. Undo restores it.
4. I does nothing. J selects item 3; a left swipe now moves no row. Press Back. Swipe `300,130@0 → 200,130@200`: row 4 opens. Send `200,130@0 → 260,130@400`, ending in cancel: still open. Repeat, ending in a lift: still open. Then `200,130@0 → 261,130@400`, lifted: closed.

Replay points through a test adapter, then try the same motions on your emulator or simulator.

## Hints

- Make one recognizer that takes events and returns a decision, separate from drawing.
- Your toolkit has its own gesture priority. Make sure it does not decide before your rules do.

## Extra challenge

Add gliding after a fast vertical lift, which the next touch stops.
