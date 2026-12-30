# 39. Location Radius Search API

Build an API that finds places within a chosen distance on a flat park map. It helps visitors find nearby spots, and shows you how to make searching faster.

**Time:** about 8–12 hours

Before you start, you should know how to calculate the distance between two points, load many records, and time a request.

## What to build

- `POST /places` takes `id`, `x`, and `y` (whole meters from -10000 to 10000) and returns `201`. Return `400` for bad input and `409` for a used ID. `POST /places/bulk` takes `places`, up to 10,000, and saves all (`201`) or none, with the same errors.
- `GET /search?x=…&y=…&radius=…&method=…&limit=…` returns `200` with `total`, `results`, and `checked`. A place matches when its distance is at most the radius.
- `x`, `y`, and `radius` are required whole numbers, and `radius` is at least 0. `method` is `scan` or `grid`. `limit` is 1 to 100, default 10. Otherwise return `400`.
- Each result has `id` and `distance`, rounded to 2 decimals. Sort by distance, then ID as text. `total` counts all matches, ignoring the limit.
- `scan` checks every place. `grid` groups places into squares 100 m wide: a place is in column floor(x ÷ 100) and row floor(y ÷ 100), where floor rounds down. It checks only places in cells touching the square from x − radius to x + radius and y − radius to y + radius.
- `checked` is how many places had their distance tested. Both methods give the same matches.
- Keep places after a restart.

## Sample places

| ID | x | y |
| :--- | ---: | ---: |
| A | 0 | 0 |
| B | 3 | 4 |
| C | 6 | 0 |
| D | -3 | -4 |
| E | 150 | 0 |

For the large set, loop `col` from 0 to 399 and `row` from 0 to 249. Add ID `g-<col>-<row>` at x = 1000 + 10 × col and y = 1000 + 10 × row. This adds 100,000 places.

## Build and check

1. Search simply. Add A to E. Scan from (0, 0) with radius 5: `total` 3, in order A, B, D, with distances 0, 5, 5. `checked` is 5. Radius 6 adds C. A radius of -1 returns `400`. Adding A again returns `409`.
2. Add the grid. Radius 5 gives the same matches with `checked` 4. Radius 0 finds only A, with `checked` 3.
3. Load the large set. Search from (3000, 2000) with radius 10, using both methods. The order is `g-200-100`, `g-199-100`, `g-200-101`, `g-200-99`, `g-201-100`. `checked` is 100,005 for scan and 400 for grid.
4. Compare. Use radius 100: both give `total` 317 and 10 results. Grid checks 900. Restart and repeat. Time 100 searches with each method and write down what you see.

## Hints

- Comparing squared distances avoids rounding trouble at the edge.
- Take care with negative numbers when finding a cell.

## Extra challenge

Give places a kind, such as bench or tap, and filter by it.
