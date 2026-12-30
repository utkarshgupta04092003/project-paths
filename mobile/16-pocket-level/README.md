# 16. Pocket Level

Build a spirit level that reads phone tilt and says when a surface is flat. It helps someone hang a shelf without the reading jumping about.

**Time:** about 10–15 hours

Before you start, you should know averages, how to receive sensor readings and how to save a setting.

## What to build

- A reading has a time and two raw angles, x and y, in degrees. Ignore a reading with a blank value or an angle beyond ±90.
- **Smooth** by averaging the latest three valid readings. Show **Waiting** until there are three. If more than 1 second (1,000 ms) passes between valid readings, start again. Store times as whole milliseconds, because decimal seconds can make an exact 1-second gap look longer.
- **Level** starts when both averaged angles are within ±2 degrees. It stays until either goes beyond ±3. This gap stops flickering.
- **Set zero** (only with three readings) saves the raw averages as offsets, and subtracts them from later readings. Refuse if a raw average is beyond ±5: "Surface too tilted". **Reset zero** removes them. Offsets survive restart.
- Screen direction changes what is shown after subtracting: portrait (x, y), landscape left (y, −x), landscape right (−y, x), upside down (−x, −y). These are this app's rules.
- Changing direction, **Clear** and restarting empty the three readings and forget Level. Setting or resetting zero judges Level afresh.
- A test mode feeds typed readings and picks the direction. Show one decimal.

## Sample readings (portrait, no offsets)

| No. | Time (s) | x, y |
| :--- | ---: | ---: |
| 1–3 | 0.0, 0.2, 0.4 | (6,0), (3,0), (0,0) |
| 4–6 | 0.6, 0.8, 1.0 | (3,3), (3,3), (3,3) |
| 7–8 | 1.2, 1.4 | (3,6), (3,0) |
| 9–10 | 1.6, 1.8 | (blank,3), (95,0) |
| 11–13 | 3.0, 3.2, 3.4 | (0,0), (0,0), (3,3) |
| 14 | 4.4 | (0,3) |

## Build and check

1. Readings 1–2 show Waiting. Reading 3 shows (3.0, 0.0), not level. Reading 4 shows (2.0, 1.0), Level.
2. Readings 5 and 6 show (2.0, 2.0) and (3.0, 3.0), both Level. Reading 7 shows (3.0, 4.0), not level. Reading 8 shows (3.0, 3.0), still not level. Readings 9 and 10 change nothing.
3. Readings 11 and 12 show Waiting. Readings 13 and 14 show (1.0, 1.0) and (1.0, 2.0), both Level.
4. Clear, then feed (3,−3) three times: not level. Set zero: (0.0, 0.0), Level. Restart and feed three again: the same. Choose landscape left and feed (6,0) three times: (3.0, −3.0). Repeat for landscape right: (−3.0, 3.0), and upside down: (−3.0, −3.0). In portrait, feed (9,0) three times: (6.0, 3.0). Set zero is refused. Reset zero: (9.0, 0.0).

Optional real-device check: many emulators can fake tilt, and some simulators cannot. Sensor axes and units differ between platforms, so convert them to your x and y after reading the official docs.

## Hints

- Keep raw readings in the list. Subtract and rotate only for display.
- Compare unrounded averages.

## Extra challenge

Draw a moving bubble that stops at the edge of its circle.
