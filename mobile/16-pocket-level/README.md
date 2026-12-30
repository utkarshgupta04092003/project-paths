# 16. Pocket Level

Read device tilt and indicate when a surface is level.

**Time:** about 10–15 hours

Before you start, you should know averages and sensor callbacks.

## What to build

- Support portrait and landscape axis mapping.
- Smooth each displayed axis with the latest three valid readings.
- Show waiting until a full window exists.
- Show level when both averaged absolute angles are at most 2 degrees.

## Sample fixture

Feed portrait samples (0,0),(3,0),(3,3),(6,3). For the landscape fixture map raw (x,y) to displayed (y,-x) and clear prior samples on orientation change.

## Build and check

1. After the first two portrait samples show waiting.
2. At sample three average to (2,1) and mark level.
3. At sample four average to (4,2) and mark not level.
4. Rotate and feed three identical raw (3,0) readings: display (0,-3) and mark not level.

## Hints

- Separate axis mapping from smoothing so fixture tests require no hardware.

## Extra challenge

Add calibration offsets and a reset action.
