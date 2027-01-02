# 22. Haptic Feedback Settings

Build a door counter app that confirms taps with short vibrations, and lets people control them. It helps a volunteer count visitors without staring at the screen.

**Time:** about 5–8 hours

Before you start, you should know how to handle button taps, save settings and write a small replaceable part of your code (so a fake can stand in for the phone).

## What to build

- A count of people in a room with capacity 5. **+1** is rejected when the count is 5 or more, **−1** when it is 0. **Reset** sets the count to 0, empties the pulse log and forgets earlier ticks.
- Each +1 or −1 tap makes at most one **pulse** (a short vibration): **error** if rejected, otherwise **warning** if a +1 makes the count exactly 5, otherwise **tick**. Every result also shows on screen in words.
- A tick is skipped if less than 100 ms passed since the last tick that played. Skipped ticks do not restart this wait. Warnings and errors are never limited.
- Settings, saved across restarts: **Vibration** On or Off, and **Which pulses**: All, or Warnings and errors. If vibration is off, the phone's touch feedback setting is off, or the device cannot vibrate (then the settings screen says so), nothing pulses.
- A **Door B** test button adds people who came in elsewhere. It may push the count above 5. It is not your tap, so it never pulses.
- Send pulses through one adapter (a small replaceable part). A fake adapter logs them with their time. A test screen controls the clock, a pretend phone setting and whether the device can vibrate. On a real phone, let the system apply its own setting; an app may not be able to read it.

## Sample taps

Start with count 0, vibration On, All, phone setting on, and a device that can vibrate.

| Tap | Time (ms) | Button |
| :--- | ---: | ---: |
| 1 | 0 | −1 |
| 2 | 200 | +1 |
| 3 | 250 | +1 |
| 4 | 300 | +1 |
| 5 | 399 | +1 |
| 6 | 410 | +1 |
| 7 | 420 | +1 |
| 8 | 430 | −1 |
| 9 | 440 | +1 |
| 10 | 600 | +1 |

## Build and check

1. Build the counter and replay taps 1–10. The final count is 5. Taps 1, 7 and 10 are rejected.
2. Add the fake adapter, Reset and replay. The log is: 0 error, 200 tick, 300 tick, 410 warning, 420 error, 430 tick, 440 warning, 600 error. That is 3 ticks, 2 warnings and 3 errors.
3. Add the settings. Choose Warnings and errors, Reset and replay: 5 pulses, at 0, 410, 420, 440 and 600. Then try three cases one at a time, with Reset and replay each time: vibration Off, phone setting off, cannot vibrate. Each logs nothing, and the count still ends at 5. Restart with vibration Off: it stays Off.
4. Restore all settings to their starting values and Reset. With one second between actions: Door B adds 4, tap +1, Door B adds 2, tap −1, tap +1. Counts are 4, 5, 7, 6, 6. The log holds only a warning, a tick and an error. Then connect the adapter to your platform's haptic call.

Emulators and simulators cannot let you feel a vibration, so the log is the proof. A real-phone check is optional.

## Hints

- Decide which pulse a tap deserves first. Apply settings and the time limit afterwards.
- Platforms offer ready-made haptic effects that follow system settings better than a raw vibration of fixed length.

## Extra challenge

Let the user set the capacity, and warn once when only one place remains.
