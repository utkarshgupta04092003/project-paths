# 41. Browser Vector Drawing Tool

Build a small drawing tool where a student making a simple diagram can edit straight-line paths, snap points to a grid, and export a clean file.

**Time:** about 18–24 hours

Before you start, you should know how to draw shapes in a web page, handle pointer dragging, and convert screen positions into your own coordinates.

## What to build

- Show a page 800 wide and 600 tall in drawing units, with zoom at 100% and 200%. A path is a chain of points joined by straight lines. Users can start a path, add points by clicking or typing X and Y, and finish it. Discard a path with fewer than two points.
- Let users select a point, drag it, delete it, or type its X and Y and apply both together. Deleting that leaves one point removes the whole path. Reject blank, non-whole, or off-page typed values and keep the old point. Dragging stops at page edges.
- Offer snapping to a 20-unit grid. When on, a moved point goes to the nearest grid crossing. Exactly halfway goes to the larger number. When off, store whole units. Turning snapping on moves nothing by itself.
- Provide Undo and Redo. One drag, typed change, arrow press, or deletion is one step. A move that changes nothing adds no step. A new edit clears Redo.
- Support keyboard use: Tab reaches points, and arrow keys move one by 1 unit, or 20 with snapping on.
- Export an SVG file (a text format for line drawings) with one `polyline` element per path, in creation order, and `points` written like the sample below. Save paths across reloads. At 360 pixels wide, only the drawing area may scroll sideways.

## Sample drawing

Load these on the first visit:

| Path | Points (X,Y) |
| :--- | :--- |
| A | `100,100 300,100` |
| B | `100,200 200,300 300,200` |

## Build and check

1. Show both paths and export. Open the file as text. The two `points` values should match the table exactly.
2. Select B's middle point and apply X 240, Y 340. Export: B is `100,200 240,340 300,200` and A is unchanged. Undo restores `200,300`. Redo gives `240,340`. Undo once more.
3. Turn snapping on. Apply X 250, Y 330 to that point; it should become `260,340`. Undo, then drag it and release within 8 units of (240, 340). It should be exactly `240,340`. Zoom to 200% and drag A's right end to near (360, 120), again within 8 units. A should be `100,100 360,120`.
4. Turn snapping off. Using the keyboard, press Left twice on A's right end, giving `358,120`. Delete that point: only B remains. Undo: A returns as `100,100 358,120`. Reload and check both paths. Start a path, add one point, and finish: there are still two paths. Try X 900 and expect rejection. Check the page at 360 pixels wide.

## Hints

- Keep positions in drawing units. Zoom should change only how they are shown.
- Record one undo step when a drag ends, not on every pointer movement.

## Extra challenge

Add curves with draggable handles that control how each curve bends.
