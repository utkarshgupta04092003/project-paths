# 39. Physics Concept Playground

Build a moving-ball experiment that helps students connect speed, time and distance.

**Time:** about 10–14 hours

Before you start, you should know how to animate something on a web page, check number inputs, draw a simple graph, and use distance = speed × time.

## What to build

- Move a ball along a 0–50 metre track at constant speed. Show simulated time and position with two decimal places.
- Let users set speed from 0 to 10 metres per second in steps of 0.5, and a whole stop time from 1 to 20 seconds. Start with 2 and 5. Reject other or blank values and keep the last valid one.
- Changing either setting returns time and position to zero and pauses.
- Offer Start, Pause, Reset and “Step 1 second”. Start also resumes. Step works while paused.
- Stop exactly at the stop time or track end, whichever comes first, even during a step. At the track end, say “Reached the end”. Further Start or Step presses do nothing until reset.
- Show a position–time graph, plus a table with rows for each whole second reached. Clear both on reset.
- Do not jump ahead after a pause or a hidden browser tab. Hiding the tab pauses the run.
- Save speed and stop time. A reload starts paused at zero.
- Support keyboard use. At 360 pixels wide, controls, track and graph must fit.

## Sample experiments

| Speed (m/s) | Stop time (s) | Final time (s) | Final position (m) |
| ---: | ---: | ---: | ---: |
| 2 | 5 | 5.00 | 10.00 |
| 3 | 5 | 5.00 | 15.00 |
| 10 | 20 | 5.00 | 50.00 |
| 0 | 20 | 20.00 | 0.00 |

## Build and check

1. Run the first experiment. It should take about 5 seconds and finish as shown. Table positions from second 0 to 5 should be 0, 2, 4, 6, 8, 10 metres. The graph should be a straight rising line.
2. Set speed to 3. Check for zero time and position, then run to 5.00 seconds and 15.00 metres.
3. Reset and press Step twice: expect 2.00 seconds and 6.00 metres. Start, then pause before the finish. Wait 10 seconds and check that nothing changes. Resume and finish at 15.00 metres. Reset, start again and switch tabs during the run. It should be paused when you return.
4. Using only the keyboard, run the last two experiments. The third should say “Reached the end”; the fourth keeps the ball still. Try speed 10.5 and a blank speed: it should remain 0. Reload and check for speed 0, stop time 20, and zero elapsed time. Check at 360 pixels wide.

## Hints

- Calculate position from simulated time, not from the number of frames drawn.
- Add time only while running, and limit it before calculating position.
- Let the ball, readout, graph and table use the same time value.

## Extra challenge

Add constant acceleration and compare its graph with constant speed.
