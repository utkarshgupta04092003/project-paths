# 59. Browser GIS Workbench

Build a small map tool that helps a park volunteer lay layers over each other, draw an area and measure it.

**Time:** about 25–35 hours

Before you start, you should know how to draw shapes from coordinates, turn a click into a map position, read a local file, and use basic geometry.

## What to build

- Show a flat map 200 meters across (x, rightward) and 150 meters up (y). Its coordinate system (the meaning of the numbers) is `park-metres`, measured from the bottom left.
- Import layer files of polygons (closed shapes) or points. Turn each layer on or off. Importing the same layer name replaces it.
- Reject a damaged file, or one whose `crs` is missing or different. Name the problem and change nothing.
- Draw one area by clicking corners, rounded to whole meters, or typing them. “Finish” closes it. A new area replaces the old one.
- Reject fewer than three corners, points outside the map, a repeated corner, zero area, or edges that cross. Keep the old area.
- Show area in square meters and perimeter (distance around) in meters, to one decimal. Selecting a polygon in a layer shows its measurements too.
- List points from visible point layers that lie inside your area. Points on its edge count. Sort by ID.
- Save layers, visibility and the area across reloads. Support keyboard use and a 360 pixel wide page.

## Sample layers

Save each as a JSON file.

```json
{"name":"Meadow","crs":"park-metres","type":"polygons","features":[
 {"id":"M1","points":[[50,0],[150,0],[150,100],[50,100]]}]}
```

```json
{"name":"Benches","crs":"park-metres","type":"points","features":[
 {"id":"B1","points":[[20,20]]},{"id":"B2","points":[[80,80]]},
 {"id":"B3","points":[[130,50]]},{"id":"B4","points":[[100,50]]}]}
```

Make a third file, `Trees`, by copying Benches, changing its name, and setting `crs` to `lat-lon`.

## Build and check

1. Import Meadow and Benches. Turn each off and on. Selecting M1 shows 10,000.0 square meters and 400.0 meters.
2. Draw (0,0), (100,0), (100,100), (0,100). Expect 10,000.0 square meters, 400.0 meters, and B1, B2, B4. Hide Benches: no points are listed. Show it again.
3. Try (0,0), (100,100), (100,0), (0,100), then just two corners. Both are rejected and the square stays. Draw (0,0), (100,0), (0,100): expect 5,000.0, 341.4 and only B1.
4. Import Trees. The message names `lat-lon`, and nothing changes. Reload: both layers and the triangle return. Replace Benches with a copy holding only B3. No bench is inside and there is still one Benches layer. Using only the keyboard, type the square again. It now contains no benches. Check the page at 360 pixels wide.

## Hints

- Keep positions in meters. Convert to screen pixels only when drawing or reading clicks.
- The screen's y grows downward, but the map's grows upward.
- Look up the “shoelace formula” for area.

## Extra challenge

Export the drawn area together with the layers currently visible.
