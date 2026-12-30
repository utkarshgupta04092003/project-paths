# 36. 3D Room Walkthrough

Build a walkthrough that lets a visitor explore a made-up club room before going there.

**Time:** about 14–20 hours

Before you start, you should know how to respond to held keys, update a picture many times a second, and use x and y coordinates. You will need to learn basic 3D drawing.

## What to build

- Draw a room with a floor, walls, closed door, table and sign. Show the viewer's position to one decimal place and facing direction in degrees.
- Move with W, A, S and D, or with on-screen buttons held by mouse. Movement follows the facing direction at 1.5 metres per second, on fast and slow computers alike.
- Turn 15 degrees with each Left or Right arrow press. Look up or down with Up and Down, up to 60 degrees. Dragging with the mouse also looks around.
- Treat the viewer as a circle of radius 0.3 metres. It cannot pass through walls or the table. When pushing diagonally against a surface, slide along it.
- Stop moving when keys or buttons are released, or the window loses focus.
- Press R or “Reset” to restore the starting position and view.
- Show the controls as ordinary page text too. At 360 pixels wide, the view and buttons must fit without sideways scrolling.

## Sample room

Positions are in metres. `x` goes from left to right, 0 to 8. `z` goes from the entrance to the far wall, 0 to 6.

| Item | Placement |
| :--- | :--- |
| Start | x 4.0, z 0.5, facing 0 degrees (toward the far wall) |
| Door | entrance wall, centred at x 4, 1 wide and 2 high |
| Table | x 3 to 5, z 2 to 3, height 0.8 |
| Sign | centre of far wall: “Move: WASD. Turn: arrows. Reset: R.” |

Eye height is 1.6 metres. Turning right reaches 90 degrees; turning left from 0 reaches 345.

## Build and check

1. Draw the room from the start. You should see the table and sign. Look up and down, and check that both stop at 60 degrees. Reset.
2. Hold W until movement stops: the position should be x 4.0, z 1.7. Hold S: it should stop at z 0.3. Hold D: it should stop at x 7.7.
3. Continue with W to reach z 5.7, then A to reach x 0.3, then S to reach z 0.3. The A walk should take about 5 seconds. Switch windows while holding a key; movement should stop.
4. Press R. Press Right six times, check for 90 degrees, and hold W. You should stop at x 7.7, z 0.5. Reset, then hold W and D together. You should pass the table, slide along the right wall and finish at x 7.7, z 5.7. Use the mouse buttons to move, then check at 360 pixels wide.

## Hints

- Test movement on a flat top-down drawing before adding 3D.
- Try the x movement and the z movement separately against each obstacle.
- Multiply speed by the time since the last update.

## Extra challenge

Open the door and add a second room beyond it.
