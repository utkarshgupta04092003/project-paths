# 08. Annotated Image Gallery

Build a small gallery where a teacher can pin notes to parts of a picture, so students see exactly what each note means.

**Time:** about 10–14 hours

Before you start, you should know how to position one element on top of another, read where a click happened, and save data in the browser.

## What to build

- Show two images. Each has its own numbered note markers. Scale images to fit without stretching them.
- Let users add a note by clicking the image, then edit or delete it. Reject blank text and text over 200 characters.
- Keep each marker's center on the same spot of the picture at every size. Do not round saved positions to whole pixels.
- For keyboard use, provide an “Add note” button that places a marker in the center. Arrow keys move the focused (selected for typing) marker by 1% of the image's width or height. Shift plus an arrow moves it 10%. Stop at the edges.
- Let Enter open a note. Let Escape close it and return focus to its marker.
- Save changes across reloads. An image without notes says “No notes yet”. The page must work at 360 pixels wide.

## Sample images and notes

In any drawing program, make these two white images:

- Image A, 1000 by 500 pixels. Draw a red circle centered at (500, 125) and a blue square centered at (800, 400).
- Image B, 600 by 900 pixels. Draw a green circle centered at (150, 450).

Positions count pixels from the top left, first across and then down. Load these notes on the first visit only:

| Note | Image | Across | Down |
| :--- | ---: | ---: | ---: |
| Red circle | A | 50% | 25% |
| Blue square | A | 80% | 80% |
| Green circle | B | 25% | 50% |

## Build and check

1. Show both images with their notes at full size. Each marker should sit on its shape. Using only the keyboard, open each note, close it with Escape, and check that focus returns.
2. Display image A at 500 by 250. Its markers should be at (250, 62.5) and (400, 200), within one pixel. Check that they still cover their shapes at 360 pixels page width.
3. On image B, press “Add note”. Try blank text, then 201 characters. Both should be rejected. Save “Top area”. Press Shift+Up twice, then Up five times. At full size it should be at (300, 225). Press Shift+Left six times. It should stop at (0, 225). Reload and check that it stays there.
4. Click image A to add a note there, then delete it. Change “Red circle” to “Start here”, delete “Blue square”, and reload. Image A should have only “Start here”. Delete it and reload. Check for “No notes yet”.

## Hints

- Store each position as a fraction of the image's width and height.
- Make the marker layer exactly the same size as the displayed image.
- “No saved data” and “an empty list of notes” mean different things.

## Extra challenge

Let users draw a rectangle around a detail as well as adding a point.
