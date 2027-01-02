# 26. Software Triangle Renderer

Build a program that draws filled triangles without a graphics library. Games and 3D tools build their pictures from triangles like these.

**Time:** about 10–15 hours

Before you start, you should know coordinates, line equations and writing binary files.

## What to build

- A canvas is W×H pixels, 1 to 1024 each. x grows right and y grows down. The centre of pixel (x, y) is (x+0.5, y+0.5).
- `tri C x0 y0 x1 y1 x2 y2` paints with letter C. Coordinates are from −1000 to 1000 in steps of 0.5; they may lie outside the canvas.
- A pixel is painted if its centre is inside the triangle. A centre exactly on an edge counts only if every edge it lies on is a top or left edge.
- A top edge is flat (horizontal) with the triangle below it. A left edge is any other edge with the triangle on its right (larger x).
- Vertex order does not matter. Three points on one line print `degenerate` and paint nothing. Later triangles paint over earlier ones.
- `show` prints the canvas, `.` for empty. `hits` prints how many times each pixel was painted.
- `save` writes a PPM image: the text `P6`, new line, width, space, height, new line, `255`, new line, then 3 colour bytes per pixel, row by row. Empty is black; choose a colour for each letter.

## Sample scene

Canvas 8×6.

```text
tri A 0 0 4 0 0 4
tri B 4 0 4 4 0 4
tri C 6 2 10 6 2 6
tri D 0.5 0.5 3.5 0.5 3.5 2.5
tri E 0.5 0.5 3.5 2.5 0.5 2.5
```

## Build and check

1. Line 1 paints 6 pixels: three in row 0, two in row 1, one in row 2, all from column 0. Line 2 paints 10. Together they fill columns 0–3 of rows 0–3, each pixel once.
2. Line 3 paints 15: column 5 in row 2, columns 4–6 in row 3, 3–7 in row 4, and 2–7 in row 5. `tri C 2 6 6 2 10 6` paints the same pixels. `tri F 0 0 2 2 4 4` is `degenerate`; `tri G 20 0 24 0 20 4` paints nothing.
3. On a clean canvas, run all five lines. D paints 4 pixels and E paints 2. Six pixels have 2 hits. `show` prints:

```text
DDDB....
EEDB....
ABBB.C..
BBBBCCC.
...CCCCC
..CCCCCC
```

4. Save that picture: the file is 155 bytes. Then on a 64×64 canvas, make squares of side 8 with top-left corners at (8i+0.5, 8j+0.5), for i and j from 0 to 7. Split each from top-left to bottom-right into two triangles. Every pixel has exactly 1 hit, whatever the drawing order.

## Hints

- Double all coordinates inside your program. Then you need only whole numbers.
- The sign of a cross product tells which side of an edge a point is on.

## Extra challenge

Give each vertex a colour and blend the three colours across the triangle.
