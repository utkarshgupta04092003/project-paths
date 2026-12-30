# 38. Local Comic Page Designer

Build a page designer that helps a young comic maker arrange panels and captions, then export a clean picture.

**Time:** about 16–22 hours

Before you start, you should know how to draw and drag rectangles, save data in the browser, and turn a drawing into an image file.

## What to build

- Use a 1000 by 1500 unit page. Each panel carries a 300 by 80 caption, placed 20 units from its left and bottom edges. Users can edit its text, which must be 1–40 characters.
- Let users add and delete panels, and move or resize them by dragging. A new panel is 400 by 300 at (50, 50), on the top layer, captioned “New”. Keep panels inside the page and at least 340 by 120.
- List panels by layer (which is drawn on top). “Forward” and “Back” move the selected panel and its caption one layer.
- While dragging, snap an edge (jump it into line) within 10 units of a panel edge or the 50-unit page margin. Show a guide line.
- Select panels in the list. Arrows move by 10. Shift+Right or Down grows width or height; Shift+Left or Up shrinks it.
- Undo and redo changes. One drag or effective key press is one step. A new change clears redo.
- Export PNG at 1000 by 1500 or 2000 by 3000, without guides or selection marks. Save the design across reloads. At 360 pixels wide, fit the page without sideways scrolling.

## Sample page

Load on the first visit. Give panels 4-unit black borders. Later rows are higher layers.

| Panel and caption | Left, top | Width, height | Fill |
| :--- | ---: | ---: | ---: |
| A: Start | 50, 50 | 900, 400 | Yellow |
| B: Surprise | 50, 500 | 900, 400 | Blue |
| C: End | 50, 950 | 900, 500 | Green |

## Build and check

1. Draw the sample. Using the keyboard, select B and press Up ten times. Its top should be 400 and its caption's top 700. B should cover the lower part of A's caption.
2. Move A Forward once. The order from bottom should be B, A, C, and A's caption should be fully visible. Export at 1000 by 1500; the overlap at (500, 425) should be yellow.
3. Select C and press Shift+Up ten times. Its height should be 400 and caption top 1250. Undo ten times: expect 500 and 1350. Redo ten times, then undo ten. Press Shift+Down ten times; height stops at 550. Undo five times and check for 500.
4. Drag C's top close to B's bottom at 800. It should snap and show a guide. Undo once; top returns to 950. Reload and check B's position and layer order. Export at 2000 by 3000. B's caption should start at (140, 1400), with no editor marks. Check at 360 pixels wide.

## Hints

- Store positions in page units and scale only for display and export.
- Work out a caption's position from its panel instead of saving it separately.
- Save an undo state when a drag ends, not on every mouse move.

## Extra challenge

Let users save a layout as a blank template.
