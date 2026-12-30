# 48. Progressive Image Viewer

Build a viewer that helps someone on a slow connection see a large map quickly, then load sharp detail only where they look.

**Time:** about 18–24 hours

Before you start, you should know how to load images in code, position them on top of each other, serve a folder on your computer, and read the browser's network panel.

## What to build

- Use a 320 by 320 pixel viewing box with Fit, 25%, and 100% zoom. Start at Fit, which shows the whole image. Zoom uses CSS pixels (the page's layout units).
- Load the low image first, then the medium one. Above 25%, also load full-detail tiles (small square pieces) that overlap the box. Request no other tiles, and request no successfully loaded file again during a visit.
- Keep position and size steady as sharper images replace blurry ones. Show “Preview”, “Medium”, or “Full detail” for what the visible area has.
- If a file fails, keep the best image already there and offer Retry for failed files only.
- Offer a “Go to square” field for A1 to H6, which centers it at 100%. Reject other names. Arrow keys move 250 screen pixels. Keep the box inside the image when the image is larger.
- Support keyboard use. At 360 pixels wide, the page must not scroll sideways.

## Sample images

Draw a 4000 by 3000 image as 8 columns (A–H) and 6 rows (1–6) of 500 pixel squares. Color neighboring squares differently and write each name in small 12 pixel text. Cut all 48 squares into tiles. Scale the whole image to 500 by 375 for low and 1000 by 750 for medium.

## Build and check

1. Disable the browser cache, choose a slow network, and reload. The low image appears first, then medium. No tiles are requested.
2. Go to C2: only tile C2 is requested, and its label is sharp. Press Right, then Down. Only D2, then C3 and D3, are newly requested. Press Up and Left: no new requests.
3. Rename tile F5 and go to F5. The medium view stays, with Retry. Restore the name and Retry; only F5 is requested. Rename the medium image and reload. The low preview stays with Retry. Restore it and Retry.
4. Using only the keyboard, choose Fit and check that the whole image shows. Go to A1 and press Left. The image's left edge should stay at the box's left edge. Enter `I1`; it is rejected and the view stays. Check at 360 pixels wide.

## Hints

- Describe the view as a rectangle on the full image. Then find the tiles it overlaps.
- Images can arrive in any order. Each one needs a fixed place and layer.
- Remember whether each file is waiting, loaded, or failed.

## Extra challenge

Cancel tile requests that leave the view before finishing, and allow them to load later.
