# 15. Seating Layout Editor

Build a room planner that helps an event organiser arrange desks and chairs, then keep the layout as a file.

**Time:** about 14–18 hours

Before you start, you should know how to draw a grid from data, handle keyboard events, and save and open a local file.

## What to build

- Let users set 2–12 rows and columns. Start at 6 by 6. Number rows from the top and columns from the left, beginning at 1.
- Place desks, chairs, and plants. Each fills one square. Reject placing or moving onto an occupied square.
- Let users move or delete objects with a pointer. With the keyboard, arrows move between squares, Enter places the chosen type or picks up and drops an object, Escape cancels a move, and Delete removes.
- Reject a smaller grid that would leave an object outside, and name that object.
- Export the room to a file in the format below. Importing a valid file replaces the room.
- Reject a whole import if it cannot be read, has a bad size or unknown type, places an object outside, or puts two in one square. Keep the current room.
- Save the current room across reloads. At 360 pixels wide, only the grid may scroll sideways.

## Sample files

A valid room, in a text format called JSON:

    {"rows":6,"columns":6,"objects":[
      {"type":"desk","row":2,"column":3},
      {"type":"chair","row":3,"column":3},
      {"type":"plant","row":6,"column":6}]}

`overlap.json`:

    {"rows":6,"columns":6,"objects":[
      {"type":"desk","row":1,"column":1},
      {"type":"chair","row":1,"column":1}]}

`outside.json`:

    {"rows":6,"columns":6,"objects":[
      {"type":"desk","row":7,"column":1}]}

## Build and check

1. Place the three objects in the valid room by hand. Try placing another chair on the desk; reject it. Export as `room-a.json` and check for those three positions.
2. Using only the keyboard, move the desk down two squares to row 4, column 3. Try moving the chair onto it; the chair should stay at row 3. Export twice. Both files should describe the same three positions.
3. Try changing to 5 rows. The page should reject it because of the plant. Delete the plant and try again. Reload and check for a 5 by 6 room with the desk and chair.
4. Import `room-a.json`; all three original positions should return. Import both bad files and check that nothing changes. Set the grid to 12 by 12 and check it at 360 pixels wide.

## Hints

- Store row and column numbers, not screen pixels.
- Use one rule for “may this object go here?” everywhere.
- Check all imported data before changing the room.

## Extra challenge

Add a table that covers two squares and can be rotated.
