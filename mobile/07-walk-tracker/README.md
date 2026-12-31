# 07. Walk Tracker

Build a phone app that records a walk and draws its route. It helps a walker see how far they went and compare past walks.

**Time:** about 16–22 hours

Before you start, you should know how to request location permission, receive location updates, run work while an app is in the background, save data as it arrives, and draw lines.

## What to build

- Start, pause, resume and finish a walk. Show distance in km (two decimals), active time (pauses excluded) and pace as minutes and seconds per km. Round to the nearest value, halves up. Show no pace at zero distance.
- Accept the first fix (location reading) with accuracy of 20 m or better. Ignore later fixes that are worse than 20 m, under 3 m from the last accepted fix, or need a speed above 5 m/s to reach from it.
- Ignore fixes while paused. After Resume, the next good fix starts a new route part; add no distance or speed check across the gap.
- For distance, use north = latitude change × 111,000 m, and east = longitude change × 111,000 × cos(starting latitude). Take the square root of north² + east².
- Keep recording with the screen off. If the app is killed, restore the unfinished walk. If precise location is denied, explain why recording cannot start.
- Save finished walks. Draw routes north-up at equal scale both ways; no map service is needed.
- A replay mode feeds the sample one row at a time, using its times. After a restart, it continues at the next row. A test view shows metres to one decimal.

## Sample replay

| Time (s) | Event or latitude, longitude | Accuracy (m) |
| :--- | ---: | ---: |
| 0 | 0.0000, 0.0000 | 5 |
| 30 | 0.0003, 0.0004 | 5 |
| 40 | 0.00031, 0.0004 | 5 |
| 60 | 0.0006, 0.0008 | 50 |
| 90 | 0.0009, 0.0012 | 8 |
| 100 | 0.0050, 0.0012 | 5 |
| 120 | 0.0012, 0.0016 | 5 |
| 130 | Pause | — |
| 150 | 0.0020, 0.0016 | 5 |
| 200 | Resume | — |
| 210 | 0.0030, 0.0016 | 5 |
| 240 | 0.0033, 0.0020 | 5 |

Start at time 0 and finish at time 240.

## Build and check

1. Replay through time 90. The test view shows 166.5 m and the screen 0.17 km. Rows at 40 and 60 add nothing.
2. Force-close, reopen and continue. The row at 100 adds nothing. At 120 the total is 222.0 m.
3. Finish the replay and walk: 277.5 m, 0.28 km, active time 2:50 and pace 10:13 per km. The drawing has two unconnected parts. It remains after restarting.
4. Deny location and try to start. Then allow it, turn replay off, and play a moving route in an emulator or walk safely. Turn the screen off for a minute. The route continues. Check rotation and large text.

## Hints

- Keep the filtering rules apart from the location service, so replay and real fixes share them.
- Save each accepted fix immediately.
- Background location rules differ between phone systems. Read yours early.

## Extra challenge

Show the time taken for each completed kilometre.
