# 20. Background Spoken-Word Player

Build a player for short talks that keeps each episode's place and works from the system's media controls. It helps a listener who is often interrupted.

**Time:** about 14–20 hours

Before you start, you should know how to play audio files, save data and react to app background changes.

## What to build

- List episodes in order. Choosing one plays it from its saved place, or 0 if completed. Offer Play, Pause, Back 10 and Forward 30, staying between 0 and the end.
- Save the place on pause, skip, episode change, and every 5 seconds of playing since playing last began. After a kill, restore it, paused.
- Pressing **Play** after 60 seconds or more of pause goes back 5 seconds. Choosing from the list never does.
- Reaching the end marks an episode completed and plays the next later one that is not completed. Skip missing files with a message. With none left, stop.
- An interruption (another use of audio, such as a call) pauses. When it ends, resume only if audio was playing before. Unplugging headphones pauses and cancels any automatic resume.
- Show the title and play/pause in the system media controls, following the same rules. Keep playing with the screen off.
- A test mode has a fake player, "advance N seconds", interruption and unplug buttons.

## Sample episodes

| Episode | Length (s) | File |
| :--- | ---: | ---: |
| A | 60 | present |
| B | 45 | present |
| C | 90 | missing |
| D | 30 | present |

## Build and check

Use test mode for steps 1–3.

1. Choose A, advance 20, Forward, Back: 40. Pause, force-close, reopen: A at 40, paused. Play, advance 12 and force-close at once. Reopen: 50, paused.
2. Play, pause, advance 59, Play: 50. Pause, advance 60, Play: 45. Interrupt, advance 10, end it: playing at 45. Unplug: paused. End an interruption and advance 100: still 45. Play: 40.
3. Forward: A completes and B starts. Advance 45: B completes, C is reported missing and D starts. Advance 10. Choose A: it starts at 0. Choose D: it resumes at 10. Advance 20: playback stops. A, B and D are completed.
4. Choose C: a missing-file message, and D stays current. Make real audio files of 60, 45 and 30 seconds with a free tool, turn test mode off and choose B. It starts at 0. Turn the screen off; it keeps playing. Pause from the system controls.

If your emulator or simulator does not show media controls or keep audio running, a real phone check is optional.

## Hints

- Send screen buttons, system controls and test buttons to one set of actions.
- Background audio needs platform-specific setup. Read yours before writing the player.

## Extra challenge

Add playback speeds, keeping saved places in audio seconds.
