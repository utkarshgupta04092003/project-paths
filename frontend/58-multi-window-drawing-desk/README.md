# 58. Multi-Window Drawing Desk

Build a drawing desk that helps a teacher show a clean canvas on a projector while keeping the controls in a second window.

**Time:** about 20–30 hours

Before you start, you should know how to draw lines on a canvas, send messages between two windows of the same site, and save data in the browser.

## What to build

- A canvas window shows an 800 by 500 drawing area, scaled to fit. A controls window picks color (Black, Red, Blue) and width (2, 8, 16), starting with Black and 2.
- Draw with a pointer, or by keyboard: a cursor starts at the center, arrows move it 10 units, and Space starts and ends a line. It stops at the edges.
- A stroke (one line from start to end) keeps the color and width chosen when it began.
- Both windows offer Undo and Clear. Controls list each stroke's number, color and width. Undo reverses the last stroke or Clear. With nothing to undo, or during a stroke, it does nothing. Clear does nothing on an empty canvas or during a stroke.
- Drawing, undo history and chosen settings survive closing and reloading either window.
- If the canvas window closes, controls say “Canvas closed” within 3 seconds and disable editing.
- A second canvas window says “Canvas already open” and cannot edit.
- All buttons work by keyboard. Both windows fit at 360 pixels wide.

## Sample drawing

Start with no saved data. Positions are across, then down, from the top left.

| Stroke | Color | Width | From | To |
| :--- | ---: | ---: | ---: | ---: |
| First | Red | 8 | 100, 100 | 300, 100 |
| Second | Blue | 8 | 300, 100 | 300, 300 |

## Build and check

1. Open both windows. Choose Red and 8. By keyboard, move Left 30 times and Up 15 times, press Space, move Right 20 times, and press Space. Both windows should report one Red stroke of width 8.
2. Choose Blue. Press Space, move Down 20 times, and press Space. Undo from controls: only Red remains. Undo from the canvas: nothing remains. Undo again: no change.
3. Press Space, move Left 20 times, and press Space. Clear, then Undo: one Blue stroke returns. Start a stroke, move Right 5 times, choose Black in controls, return, move Right 5 times, and finish. The list shows two Blue strokes. Close and reopen controls. It shows Black, 8 and both strokes, and the canvas is unchanged.
4. Close the canvas and check the message and disabled buttons. Reopen it: both strokes return. Open a second canvas and check its message. Close it, reload both remaining windows, and check the same list. Check both at 360 pixels wide.

## Hints

- Let one window own the drawing. The other asks it to make changes.
- A new window needs the whole current state. Later messages can be small.
- A closing window cannot always say goodbye. Regular “still here” messages help.

## Extra challenge

Let a third window show a read-only preview.
