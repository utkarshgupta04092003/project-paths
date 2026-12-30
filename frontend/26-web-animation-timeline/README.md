# 26. Web Animation Timeline

Build a small animation editor that helps a beginner see how key points control a moving, growing square.

**Time:** about 12–16 hours

Before you start, you should know how to draw a shape, update it over time, calculate a value between two numbers, and save data in the browser.

## What to build

- Show a square on a stage 400 units wide, scaled to fit. A key point stores a time (0.0 to 10.0 seconds, in 0.1 steps), x (left edge, 0 to 300), and size (width, 20 to 100). X and size are whole numbers.
- Let users add, edit, and delete key points, listed by time. Reject bad values and two points at one time, and keep the old data. Disable deletion of the last point.
- Between two points, x and size change at a steady speed. Before the first point, use its values. After the last, hold the last values. Show x and size rounded to whole numbers.
- Provide a time slider from 0 to 10. Left and Right move 0.1 second, and Shift plus an arrow moves 1 second.
- Play runs at real speed to the last point, then stops. If already there or later, it starts from 0. Provide Pause. Any edit also pauses.
- Save key points across reloads. The time starts at 0 after loading.
- Support keyboard use. At 360 pixels wide, nothing should scroll sideways.

## Sample key points

Load these on the first visit only.

| Point | Time (s) | X | Size |
| :--- | ---: | ---: | ---: |
| A | 0.0 | 0 | 20 |
| B | 2.0 | 100 | 60 |

## Build and check

1. At 1.0 second, check for x 50 and size 40. At 0.0, expect 0 and 20. At 2.0 and 5.0, expect 100 and 60.
2. Move B to 4.0 seconds. At 2.0, expect x 50 and size 40. At 1.0, expect 25 and 30. Go to 0 and press Play. It should stop at 4.0 after about four seconds.
3. Add C at 6.0 with x 300 and size 20. At 4.5, expect 150 and 50. At 5.0, expect 200 and 40. Try moving C to 4.0, setting its x to 301, and setting its time to 10.5. All should be rejected.
4. Add D at 1.0 with x 100 and size 20. At 0.5, expect x 50 and size 20. At 2.5, expect 100 and 40. Delete A. At 0.0, expect 100 and 20. Reload and check for D, B, C. Using only the keyboard, delete two points and check that the last cannot be deleted. View at 360 pixels wide.

## Hints

- Write one function that turns a time into x and size. Use it for both the slider and Play.
- Measure elapsed time from a clock. Screen updates do not arrive at exact intervals.
- Whole tenths of a second avoid tiny decimal errors.

## Extra challenge

Let each gap between points choose steady motion or a slow start and finish.
