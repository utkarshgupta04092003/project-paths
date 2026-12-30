# 47. Large Diagram Navigator

Build a navigator that helps an engineer move around a diagram of 5,000 connected items and find one quickly.

**Time:** about 20–28 hours

Before you start, you should know how to draw many shapes in a browser, convert between diagram and screen positions, and measure page speed with developer tools.

## What to build

- Offer zoom steps 10%, 25%, 50%, 100%, 200%, and 400%. Zoom around the view's center, and stop at both ends. At 100%, one diagram unit is one screen pixel.
- Below 50%, show group boxes with name and node count, plus the link between groups. From 50%, show nodes (items) and their links.
- Pan by dragging or arrow keys. An arrow press moves 100 screen pixels. Show the view center and zoom as numbers, rounded to whole values.
- Search a full node name, ignoring case. Center it, keep the zoom, and highlight it, or its group when zoomed out. Show its group, position, and linked neighbors by name.
- Searching `bridge` offers the link between groups. Choosing it centers its midpoint. A missing name shows “No match” and keeps the view. A blank search does nothing.
- Use keyboard-accessible search and controls. Fit 360 pixels wide. Aim to show search results within 200 milliseconds on your computer.

## Sample diagram

Name nodes `N0001` to `N5000`. Groups 1 to 10 each take the next 500. Arrange group boxes in two rows of five. Their top-left nodes are 1200 units apart across and 1000 down; group 1 starts at (0, 0).

Inside a group, place nodes left to right, 25 per row and 20 rows, 40 units apart. Link each node to the next in the same group. Add one bridge, `N0500` to `N2501`. The first view is centered at (2880, 880), at 10%.

## Build and check

1. Start at center (2880, 880), 10%. Expect ten groups of 500 and one link between Groups 1 and 6.
2. Search `n1234`. Expect center (2720, 360), still 10%, with Group 3 highlighted. Zoom to 100%. N1234 should be highlighted, with neighbors N1233 and N1235. Press Right once; the center becomes (2820, 360).
3. Search `bridge` and choose it: center (480, 880), still 100%. Search N0500: center (960, 760), neighbors N0499 and N2501. Search N0501: center (1200, 0), only neighbor N0502.
4. Search N5001. Expect “No match”, center (1200, 0), and 100%. Use search, zoom, and pan by keyboard at 360 pixels wide. Record how long five searches take.

## Hints

- Draw only what is near the visible area.
- Keep the diagram data fixed. Panning and zooming change only the view.
- Build a name lookup once instead of checking every node on each search.

## Extra challenge

Let users save named views and return to them after a reload.
