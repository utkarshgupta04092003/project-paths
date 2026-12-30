# 16. Image Crop and Resize Studio

Build a tool that helps a newsletter editor cut one picture into square and wide versions of the right size.

**Time:** about 12–16 hours

Before you start, you should know how to load a local image, draw part of it onto a new image, and convert between screen and image positions.

## What to build

- Offer two crop shapes (the parts to keep): square, and wide at twice as wide as high. Start each as the largest centred area that fits. Remember each separately. Round any part of a pixel down.
- Show a live preview and the crop's left, top, width, and height in image pixels.
- Let users drag the crop or move it 10 pixels with arrow keys. It stops at image edges.
- Let users enter a whole-number width of at least 100. Keep the shape and centre, then shift the crop inside the image if needed. Change too-small or too-large widths to the nearest limit. Reject other input.
- Export the chosen shape as a PNG, 150, 300, or 600 pixels wide.
- If a chosen file is not a readable image, explain this and keep the current one.
- Save crop values by file name and size. After a reload, choosing that file again restores them.
- Controls must work with a keyboard and fit a page 360 pixels wide.

## Sample image

Make a white 1200 by 800 PNG. Draw a red circle 200 pixels across, centred at (600, 400), counting across then down from the top left. Draw a black 40 by 40 square in the top-left corner. Also save plain text as `broken.png`.

## Build and check

1. Load the image. Square should show left 200, top 0, size 800 by 800. Wide should show left 0, top 100, size 1200 by 600. Both previews should centre the circle.
2. Export square at width 300. Expect 300 by 300 pixels and a circle about 75 across. Export wide at 600. Expect 600 by 300 pixels and a circle about 100 across.
3. Set square width to 400: expect left 400, top 200. Using only the keyboard, press Left 50 times and Up 30 times. It should stop at (0, 0). Export at 300; the black square should measure about 30 by 30, with no red. Enter width 900 and expect 800. Then enter 50; expect width 100 at left 350, top 350.
4. Reload and choose the image again. Those square values and the original wide values should return. Choose `broken.png` and check that the image remains. Check the page at 360 pixels wide.

## Hints

- Store the crop in the original image's pixels, not the preview's.
- Preview and export should use the same four numbers.
- Work out size limits before position limits.

## Extra challenge

Export all three widths of one crop with a single action.
