# 29. Diagram Workspace

Build a diagram editor that helps a team sketch a process with boxes and connecting lines.

**Time:** about 14–18 hours

Before you start, you should know how to draw shapes and lines, handle pointer dragging and key presses, and save data in the browser.

## What to build

- Use an 800 by 600 canvas. Boxes are 120 by 60, positioned by their top-left corner, measured right and down. Keep them fully inside.
- Add boxes at (340, 270) and delete selected ones. Names use 1 to 20 characters and are unique ignoring case.
- Move boxes by dragging. With a box focused (selected for typing), arrows move it 10 units, or 50 with Shift.
- Connect two boxes chosen from lists. Lines join their centers and follow them. Reject a box joined to itself or a second line for the same pair, in either order.
- List connections in creation order, with names and center positions. Deleting a box also removes its connections.
- Undo reverses one add, connect, delete, or move. A full drag or one key press is one move. Actions that change nothing are not recorded.
- Save the diagram, not undo history. With no boxes, show “No boxes yet”.
- Support keyboard use. At 360 pixels wide, only the canvas area may scroll sideways.

## Sample diagram

Load these boxes on the first visit only, with lines Start–Review, then Review–Done. This load cannot be undone.

| Name | X | Y |
| :--- | ---: | ---: |
| Start | 100 | 100 |
| Review | 300 | 100 |
| Done | 500 | 300 |

## Build and check

1. The list should read Start (160,130)–Review (360,130), then Review (360,130)–Done (560,330). Undo should be disabled.
2. Focus Review. Press Shift+Down twice, then Right once. It should be at (310, 200), and both lines should use center (370,230). Undo three times to restore (300, 100). Drag it elsewhere, undo once, and check again.
3. Connect Start–Done. Try Done–Start, Start–Start, and adding a box named `start`. All should be rejected. Delete Review, leaving only Start–Done. Undo once. Review and all three connections should return in their old order.
4. Focus Start and press Shift+Left three times. It should stop at x = 0. Undo once and expect x = 50. Reload: Start stays there, all three lines remain, and Undo is disabled. Using only the keyboard, delete every box. Reload and check for “No boxes yet”. View at 360 pixels wide.

## Hints

- Store connections as box IDs, not line coordinates.
- Undo is easier if you keep a copy of the diagram before each change.
- Convert pointer positions from screen pixels into canvas units.

## Extra challenge

Add arrowheads that stop at box edges, so they are never hidden under a box.
