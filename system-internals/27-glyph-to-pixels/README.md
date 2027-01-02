# 27. Glyph to Pixels

Build a tiny font renderer that turns the outlines of glyphs (letter shapes) into pixels. Every screen that shows text does a finer version of this job.

**Time:** about 12–17 hours

Before you start, you should know coordinates, line equations and parsing a text file.

## What to build

- Read a font file. A contour (closed outline) starts at a point. `L x y` draws a straight edge; `Q cx cy x y` draws a curve with control point (cx, cy). The last point joins back to the first.
- Replace each curve by 8 straight edges, ending at t = 1/8, 2/8 … 1, using `(1−t)²×start + 2t(1−t)×control + t²×end`.
- y grows upward. Cell (x, y) has centre (x+0.5, y+0.5). Print the top row first, `#` filled and `.` empty.
- From each centre, follow a ray to the right. An edge crosses it if `lower y ≤ centre y < higher y` and the crossing is strictly right of the centre. Count +1 for an upward edge, −1 for a downward one.
- Rule `nonzero` fills if the total is not 0. Rule `evenodd` fills if the number of crossings is odd. `nonzero` is the default.
- `render NAME W H [scale N]` draws one glyph in a W×H picture, first multiplying its points by N. Anything outside is cut off.
- `word TEXT H` draws one-letter glyphs left to right, each starting `advance` cells after the previous one started. Picture width is the sum of advances. An unknown letter prints `no glyph: x`.

## Sample font

```text
glyph O advance 6
contour 0 0 L 5 0 L 5 5 L 0 5
contour 1 1 L 1 4 L 4 4 L 4 1
glyph n advance 9
contour 0 0 Q 4 8 8 0
glyph i advance 2
contour 0 0 L 1 0 L 1 3 L 0 3
contour 0 4 L 1 4 L 1 5 L 0 5
glyph solid advance 6
contour 0 0 L 5 0 L 5 5 L 0 5
contour 1 1 L 4 1 L 4 4 L 1 4
glyph over advance 7
contour 0 0 L 4 0 L 4 4 L 0 4
contour 2 2 L 6 2 L 6 6 L 2 6
glyph cut advance 7
contour 0 0 L 4 0 L 4 4 L 0 4
contour 2 2 L 2 6 L 6 6 L 6 2
glyph tri advance 5
contour 0 0 L 4 0 L 0 4
```

## Build and check

1. `render O 5 5` fills 16 cells: the rim, with 9 empty inside. `render tri 4 4` fills 6; centres on the slope stay empty.
2. `render solid 5 5` fills 25 with `nonzero` and 16 with `evenodd`. `render over 6 6` gives 28 and 24. `render cut 6 6` gives 24 with both.
3. `render n 8 4` fills 20 cells; the column heights are 1,2,3,4,4,3,2,1. `render n 16 8 scale 2` fills 84, with heights 1,3,4,5,6,7,8,8 and then the same reversed. `render O 10 10 scale 2` fills 64.
4. `word niO 5` prints the picture below. `word nx 5` prints `no glyph: x`.

```text
.........#.#####.
...##......#...#.
..####...#.#...#.
.######..#.#...#.
########.#.#####.
```

## Hints

- Turn every contour into a plain list of edges before filling.
- Test one cell by hand and print its crossings.

## Extra challenge

Smooth the edges: sample 16 points per cell and print a darker character for more hits.
