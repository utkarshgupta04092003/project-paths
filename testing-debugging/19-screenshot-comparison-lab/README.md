# 19. Screenshot Comparison Lab

Build a tool that compares two pictures pixel by pixel and reports what changed. Web teams use such tools to notice a moved button or a lost colour before visitors do.

**Time:** about 11–16 hours

Before you start, you should know two-dimensional lists, simple HTML and CSS, and how to take a screenshot with a browser tool.

## What to build

- Pictures are grids of pixels, each with red, green and blue (RGB) values from 0 to 255. Columns are `x`, rows are `y`, both from 0.
- Different sizes give `size`; no pixels are compared.
- A pixel differs if any colour value differs by more than the tolerance `T`. A difference of exactly `T` is allowed.
- A mask `(x, y, width, height)` is a rectangle to ignore. It covers `width` columns and `height` rows, and may reach past the edge.
- Report the count and the bounding box (smallest rectangle holding all differences, given as its two corner pixels), or `none`.
- Pass when the count is at most `maxPixels`.
- Only a separate `approve` command may replace the baseline (the approved picture).

## Sample pictures

Baseline, 12 by 8, all `(255,255,255)`, except: row 0 is `(200,200,200)` for x 0–8 and `(90,90,90)` for x 9–11; x 2–5, y 3–5 is `(0,0,200)`.

The candidate is a copy with these changes: (9,0), (10,0), (11,0) become `(30,30,30)`; (5,3), (5,4), (5,5) become `(0,0,210)`; (0,7) becomes `(245,255,255)`; (1,7) becomes `(244,255,255)`; (7,2) becomes `(255,255,0)`.

## Sample code with faults

Ranges include both ends.

```text
inside(m, x, y): return m.x <= x <= m.x+m.width
                    and m.y <= y <= m.y+m.height
compare(base, cand, T, masks, maxPixels):
    hits = []
    for y from 0 to base.height-1:
        for x from 0 to base.width-1:
            if inside(m, x, y) for any m in masks: continue
            if abs(base[x,y].red - cand[x,y].red) > T: add (x,y) to hits
    box = none
    if hits: box = (min x, min y) to (max x + 1, max y + 1)
    if length(hits) < maxPixels:
        save cand as the baseline
        return pass, length(hits), box
    return fail, length(hits), box
```

## Build and check

1. Generate the pictures and write your tool. Baseline against itself with `maxPixels` 0: pass, 0, `none`.
2. No masks: with `T` 0, 9 pixels, box (0,0) to (11,7). With `T` 10, 5 pixels, box (1,0) to (11,7).
3. With `T` 10 and mask `(9,0,3,1)`: 2 pixels, box (1,2) to (7,7). Add mask `(0,6,3,5)`: 1 pixel, box (7,2) to (7,2). It passes with `maxPixels` 1 and fails with 0.
4. Make a page with no margins: white, with one plain 50 by 20 box of `(0,0,200)` at left 10, top 10. Capture at 200 by 100, scale 1. Two captures differ in 0 pixels. Move the box to left 11: 40 pixels, box (10,10) to (60,29).

## Hints

- Test the comparer on generated grids before using screenshots.
- A difference can be negative.

## Extra challenge

Save a third picture that paints each different pixel red.

## Check your findings

Each row uses `T` 0 and `maxPixels` 0 unless stated.

| Run of the sample code | Right | Wrong |
| :--- | ---: | ---: |
| No masks | 9 pixels | 5 pixels |
| Box with no masks | (0,0) to (11,7) | (0,0) to (12,8) |
| Mask `(0,6,1,1)` | 9 pixels | 3 pixels |
| Baseline against itself | pass | fail |
| Candidate is the baseline with a white column added on the right, `maxPixels` 1 | `size` | pass |
| `T` 10, both step 3 masks, `maxPixels` 2 | baseline kept | baseline replaced |
