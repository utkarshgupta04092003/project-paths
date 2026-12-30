# 19. Screenshot Comparison Lab

Detect unintended changes in a local render fixture without comparing machine-specific pixels blindly.

**Time:** about 13–19 hours

Before you start, you should know basic image data and screenshot tools.

## What to build

- Fix viewport, device scale and font.
- Compare RGB pixels exactly for the toy fixture.
- Allow documented ignored rectangles.
- Output mismatch count and bounding box.

## Sample fixture

Generate a 4×4 black reference. Candidate paint white at zero-based (1,1),(2,1),(3,3). Mask only (3,3) during the masked run.

## Build and check

1. Compare reference to itself: zero differing pixels and empty bounding box.
2. Compare candidate unmasked: three differences, box from (1,1) through (3,3).
3. Apply mask: two differences, box (1,1) through (2,1).
4. Repeat capture on the same rendering environment and check fixture values remain stable.

## Hints

- Use a generated image to test comparator behavior before testing screenshots.

## Extra challenge

Compare two browser viewport presets using independent baselines.
