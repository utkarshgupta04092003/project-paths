# 60. Browser-Based Poster Studio

Build a poster editor that helps an event organiser arrange many layers, recover from mistakes and export a sharp print file.

**Time:** about 35–50 hours

Before you start, you should know how to draw images and text on a canvas, handle dragging and zoom, and save larger data, including images, in the browser.

## What to build

- Edit an A4 page, 210 by 297 mm, with text and image layers over a fixed background. A layer list selects, hides and reorders, including “Bring to front”.
- Drag layers, or move them with arrows by 1 mm (Shift: 10 mm). Text is editable.
- One edit is one move key press, completed drag, reorder, hide or show, import, or finished text change (Enter or leaving the field).
- Zoom from 25% to 400% without changing the design. A print preview shows the page without selection marks.
- Count the revision: 0 at the start, plus one per edit. Undo and redo move it down and up. A new edit after undo clears redo.
- Autosave within 2 seconds and show “Saved”. After reload, restore the design, revision and at least 20 undo and redo steps.
- Export a 2480 by 3508 pixel PNG (A4 at 300 dots per inch).
- Import PNG or JPEG images as top layers. Explain and reject unreadable files or sides over 4,000 pixels.
- Support keyboard use and 360 pixel width. Redraw a moved layer within 100 milliseconds.

## Sample poster

Use a white background and a title, `SPRING FAIR`, at x 10, y 15, sized 190 by 30. Positions measure the top left corner from the page's top left, in mm.

Above it, add Layers 01–20 in order, four per row, each 40 by 35. Start at x 10, y 60, stepping 50 across and 45 down. Odd layers show small centered text, such as `Item 01`, on a `#FFE08A` box. Even layers are plain `#2F6FDB` images, 400 by 350 pixels.

## Build and check

1. Load the sample. Expect 21 layers and revision 0. Layer 01 is at (10,60) and Layer 02 at (60,60).
2. At 200% zoom, select Layer 01. Press Shift+Right once and Right twice: x is 22. Bring it to front (revision 4), then change the title to `SUMMER FAIR` (revision 5). Undo twice and reload. Expect revision 3, `SPRING FAIR`, x 22, and Layer 02 over Layer 01. Redo twice, then undo once. Hide Layer 20: revision 5, redo disabled.
3. Export. It is 2480 by 3508, and pixel (720,768) is yellow. Undo twice, to revision 3, and export again. That pixel is now blue. Check that the preview matches.
4. Import a text file renamed `.png`, then a 5000 by 5000 pixel image. Both are explained and rejected, at revision 3 with 21 layers. Using only the keyboard, redo and move a layer. Check the page at 360 pixels wide.

## Hints

- Store positions in millimeters. One drawing routine can then serve screen and export.
- Do not copy image data into every undo step.
- Edit with small previews, but export originals.

## Extra challenge

Add an export with 3 mm bleed (extra edge trimmed after printing) and crop marks.
