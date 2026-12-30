# 20. Background Spoken-Word Player

Build a player for a locally recorded spoken sample.

**Time:** about 13–19 hours

Before you start, you should know native media controls and file access.

## What to build

- Expose play and pause through the platform media session.
- Save position on pause.
- Keep playback position when opening the app from the system controls.
- Handle ended and missing files separately.

## Sample fixture

Use a self-recorded 20-second spoken clip or a mock adapter with exact timestamps. Test position 7 and end at 20 seconds.

## Build and check

1. Start and check the system controls name the current episode.
2. Pause through system controls at 7 and restart the app; restore at 7 and remain paused.
3. Resume, simulate playback end and show completed with a restart action.
4. Remove the fixture file before a new open and show a clear unavailable state.

## Hints

- Test state changes with a fake media adapter before checking real system controls.

## Extra challenge

Handle headphone disconnection without losing position.
