# 57. Large Network Graph Viewer

Build a viewer that helps a network volunteer find one device among thousands and see what it connects to.

**Time:** about 30–45 hours

Before you start, you should know how to draw many shapes quickly (usually on a canvas), turn a click into a position on a zoomed drawing, and find slow work with browser performance tools.

## What to build

- A node is a dot. An edge is a line between two nodes. Nodes belong to groups with fixed positions.
- At zoom 1, show one circle per group with its node count, and one line for each connected pair of groups. At zoom 2 or more, show the nodes and edges of groups in view.
- Search by full name, ignoring case and outer spaces. A match is centered at zoom 2 or more, selected and highlighted. Otherwise show “No node found”.
- Clicking a node selects it without moving the view. Selection lists its neighbors in ID order, even those off screen. No node changes position.
- Clicking an edge names its two ends.
- Hiding a group removes its nodes, edges and summary lines from drawing, clicks and neighbor lists. Searching its nodes says “Group hidden”. Hiding the selected node's group clears the selection.
- Show visible node and edge totals. Save hidden groups across reloads.
- Drag or arrow keys pan. `+` and `−` zoom. Controls work by keyboard. Nothing scrolls sideways at 360 pixels wide.

## Sample network

Generate node IDs 0 to 9999. Node IDs 0–499 form group G01, the next 500 form G02, up to G20. Name each `Node` plus its four-digit ID, such as `Node 0007`, but name ID 250 `Link A`.

In each group, join every node to the next ID, and the last back to the first. Add three more edges: 250–750, 250–5250 and 1750–2250.

Place the groups in order in a grid of five across and four down. Inside each group, place nodes by ID in rows of 25.

## Build and check

1. At zoom 1, expect 20 circles marked 500, and three lines: G01–G02, G01–G11 and G04–G05. Totals are 10,000 nodes and 10,003 edges.
2. Search `link a`. Its neighbors are Node 0249, Node 0251, Node 0750 and Node 5250. Note where Node 0300 appears, click Node 0251, then click Link A again. Node 0300 must not move. Highlighting should appear within 200 milliseconds.
3. Hide G02. Totals become 9,500 and 9,502. Link A lists three neighbors, and clicking where edge 250–750 was does not select it. Search `Node 0750` for “Group hidden”.
4. Reload. G02 stays hidden. Show it, select Link A, and check four neighbors. Hide G01: the selection clears, totals are 9,500 and 9,501, and at zoom 1 only G04–G05 has a line. Using only the keyboard, show G01, search Link A, and pan. Check the page at 360 pixels wide.

## Hints

- Draw and hit-test only what the current zoom and view need.
- Build a neighbor lookup once, not on every click.
- Use the same visibility rule for drawing, clicking and searching.

## Extra challenge

Run layout work outside the main page thread, try an automatic layout, and compare response times.
