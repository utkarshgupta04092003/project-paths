# 29. Pocket Compass

Build a compass that shows a steady heading and guides you back to a chosen direction. It helps a walker who needs more than a jumping number.

**Time:** about 10–15 hours

Before you start, you should know sine, cosine and the two-argument arctangent (atan2), and how to receive sensor readings.

## What to build

- A reading has a time, a **heading** (degrees clockwise from magnetic north, 0 to under 360) and accuracy high or low. Ignore blanks and other values. A gap over 1 second between valid readings empties the store.
- Average the latest three valid readings as directions: add their cosines and sines, then use atan2. Fewer than three shows **Waiting**. If the summed arrow's length divided by 3 is under 0.5, show **Unsteady**.
- Add the screen turn: portrait 0, landscape left 90, upside down 180, landscape right 270 (this app's rules). With **True north** on, also add the declination (the local gap between magnetic and true north) that the user typed, from −30 to 30.
- Wrap into 0–360 and round to one decimal (360.0 becomes 0.0). Use that for everything. Show a whole number, halves up, with 360 shown as 0.
- N covers 337.5 up to 22.5; NE 22.5 up to 67.5; continue every 45 degrees. Lower edges belong to the sector.
- **Set target** saves the heading. Turn = target minus current, brought between −180 (excluded) and 180. Within ±5 say **On course**; else `Turn right N°` if positive or `Turn left N°`.
- Any low reading among the three adds **Calibrate**. A test screen feeds readings and has **Clear**, which empties the readings but keeps the target.

## Sample readings

High accuracy, times in seconds, portrait, magnetic north.

| No. | Time | Heading |
| :--- | ---: | ---: |
| 1 | 0.0 | 359 |
| 2 | 0.2 | 0 |
| 3 | 0.4 | 1 |
| 4 | 0.6 | 2 |
| 5 | 0.8 | blank |
| 6 | 1.0 | 400 |

## Build and check

1. Reading 2 shows Waiting. Reading 3 shows `0° N`, not 120. Reading 4 shows `1° N`. Readings 5 and 6 change nothing.
2. Clear before each set, feeding three equal values: 22.4 shows `22° N`; 22.5 `23° NE`; 337.5 `338° N`; 337.4 `337° NW`; 359.5 `0° N`. Then sets (0, 0, 90) give `27° NE`, and (0, 180, 90) and (0, 120, 240) give Unsteady.
3. True north with declination 10: three of 355 show `5° N`. With −10, three of 5 show `355° N`. Magnetic again: three of 350 in landscape left show `80° E`.
4. Portrait: feed 350 three times and Set target. Three each of 80, 260, 170, 355, 356 and 344 give: left 90, right 90, right 180, On course, left 6, right 6. Clear, feed 10 high, 10 low, 10 high: Calibrate. It goes after two more high readings.

Then connect the platform's heading source. An Android emulator can rotate its virtual sensors; other simulators may give no compass heading, so keep the test mode. Check the official docs for units, permissions and how to get true north.

## Hints

- Averaging 359 and 1 as plain numbers points south.
- Keep the averaging code free of screen and sensor code.

## Extra challenge

Rotate a compass dial by the shortest way when the heading crosses north.
