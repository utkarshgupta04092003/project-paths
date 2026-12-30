# 54. 3D Terrain Explorer

Build a 3D hill map that helps a hiking club look closely at one area without loading every detail at once.

**Time:** about 30–45 hours

Before you start, you should know how to draw a 3D surface from a grid of points, move a camera, and load data without freezing the page.

## What to build

- The ground runs from 0 to 300 in x (across) and y (down), split into nine square tiles of side 100. Tiles are named column,row, from 0,0 at the top left.
- A low tile has 5 by 5 points. A high tile has 17 by 17. Both include the edges.
- Zoom is 1, 2, 3 or 4. The view is a ground square of side 300 ÷ zoom around a center. Move the center if needed to keep that square inside the ground.
- At zoom 3 or 4, tiles sharing some area with the view use high detail. Merely touching an edge does not count. All other tiles use low detail.
- Load tiles through your own loader with a half-second delay. Count requests. Keep loaded tiles and never request them again. A late arrival must not show high detail where it is no longer needed.
- If a tile fails, keep its low version, say which tile failed, and offer Retry. Do not retry by itself.
- Let users type a center, pan with arrow keys by 25, and zoom with `+` and `−`. A “height at x, y” box reports the nearest point of the detail now shown. On a tie, take the smaller x, then the smaller y.
- Show each tile's state: low, loading, high or failed. At 360 pixels wide, the view and controls must fit.
- A reload starts at zoom 1, center 150,150, with nothing kept.

## Sample terrain

Make each point's height with this rule (angles in radians):

`60 − (|x − 150| + |y − 150|) ÷ 5 + 5 × sin(πx ÷ 25) × sin(πy ÷ 25)`

Add a switch that makes the next high request for tile 0,0 fail.

## Build and check

1. Open the page. Expect nine low tiles and 9 requests. Height is 60 at (150,150) and 40 at (112.5,112.5).
2. Zoom to 3. Only tile 1,1 becomes high: 10 requests. Height at (112.5,112.5) is now 50.
3. Center on (175,150): tiles 1,1 and 2,1 are high, 11 requests. Return to (150,150): no new request. Center on (175,175): four high tiles, 13 requests. Zoom to 1: center returns to 150,150, all tiles show low, still 13.
4. Zoom to 3, turn on the failure switch, and center on (75,75). Tiles 1,0, 0,1 and 1,1 become high, while 0,0 shows failed over its low version: 16 requests. Retry: it becomes high, 17 requests. Using only the keyboard, pan right once. Check the page at 360 pixels wide.

## Hints

- First decide which detail each tile should show. Load afterwards.
- Remember loads in progress, not just finished ones.
- A flat top-down drawing of tile states makes mistakes easy to see.

## Extra challenge

Add a trail drawn over the ground that stays aligned when detail changes.
