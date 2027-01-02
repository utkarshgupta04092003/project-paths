# 32. Shared Image Filter Trainer

Build a trainer that learns one small filter and slides it over a picture to find a mark anywhere. It helps a made-up stamp club locate a slanted two-dot mark on cards.

**Time:** about 12–16 hours

Before you start, you should know 2D arrays, weighted sums and gradient steps (small changes that reduce a loss).

## What to build

- Pictures are 5×5, with `#` as 1 and `.` as 0. Reject other sizes or characters.
- A filter is 2×2 weights. At each of the 16 positions, multiply weights by the pixels below and add. This is convolution (without flipping the filter). The results form a 4×4 response map.
- Target maps come from the reference filter, rows `0.5 −0.5` and `−0.5 0.5`. Training may read the maps, not the filter.
- Loss is the average squared error over all positions of all training pictures. Start weights at 0, use all pictures per step, and use rate 1 for 200 steps.
- Report a mark where the response is at least 0.9.
- For comparison, train a dense model: each of the 16 outputs has its own 25 weights, one per pixel, starting at 0. Use the same loss, steps and rate.
- Save and reload the filter.

## Sample data

A mark "at (r, c)" lights pixels (r, c) and (r+1, c+1). Rows and columns count from 0. Train on five pictures: one mark at (1,1), (1,2), (2,1), (2,2), and one blank.

Test pictures:

```text
T1      T2
...#.   #....
....#   .#...
.....   .....
.....   ...#.
.....   ....#
```

## Build and check

1. Apply the reference filter to the mark at (1,1). Row by row, the map is `0.5 −0.5 0 0`, `−0.5 1 −0.5 0`, `0 −0.5 0.5 0`, `0 0 0 0`. The starting training loss is 0.125.
2. Train. In reading order, the weights after step 1 are 0.15, −0.1, −0.1, 0.15, and after step 2 are 0.255, −0.18, −0.18, 0.255. After 200 steps they match the reference within 0.000001.
3. The filter finds T1's mark at (0,3), and T2's marks at (0,0) and (3,3), with no others. The blank gives 0 everywhere.
4. On T1 the dense model outputs exactly 0 at all 16 positions, though it has 400 weights against 4. Explain why. Restart, reload the filter and repeat step 3.

## Hints

- Write the forward pass and test it before any training.
- All 16 positions add to the same four slopes.
- Which dense weights ever receive a non-zero slope?

## Extra challenge

Add a second mark, slanted the other way, and learn one filter for each. Draw the response maps as shades.
