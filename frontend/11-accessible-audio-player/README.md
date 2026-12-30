# 11. Accessible Audio Player

Build a player for a short audio tour, so a visitor can listen at a comfortable speed and read along.

**Time:** about 8–12 hours

Before you start, you should know how to play audio on a web page, respond to events that happen many times a second, and save a small setting in the browser.

## What to build

- Provide Play/Pause, a timeline (a bar for moving through the audio), and speeds of 0.5, 1, 1.5, and 2. Start at 0 seconds and speed 1.
- Show current and total time as `0:00 / 0:30`. Round current time down and total time to the nearest second.
- Highlight the last transcript line whose start time has been reached, using more than colour. Choosing a line jumps to its start without starting or pausing playback.
- On the focused timeline, Left and Right arrows move 5 seconds and stop at both ends. At the end, playback stops. Pressing Play there starts again from 0.
- Save speed and position. A reload restores them but stays paused. Use 0 or speed 1 when that saved value is invalid.
- If the recording cannot load, show a message and disable the playback controls. Keep the transcript readable.
- Make every control work with a keyboard and fit a page 360 pixels wide.

## Sample recording and transcript

Record yourself reading each line, beginning at the time shown. Use any audio editor to add silence or trim, so the file lasts exactly 30 seconds.

| Start (seconds) | Line |
| :--- | :--- |
| 0 | Welcome to the Maple Street garden. We begin at the front gate. |
| 10 | On your left are the herb beds. Gently touch a mint leaf. |
| 20 | Our last stop is the pond. Thank you for walking with us. |

## Build and check

1. Open the player. Check for `0:00 / 0:30`, speed 1, and the first line highlighted. Using only the keyboard, press Play, wait a few seconds, and pause. The time should advance, then hold still.
2. While paused, choose the third line. Expect 0:20, that line highlighted, and no sound. On the timeline, press Left once for 0:15 and the second line. Press Right once for 0:20, then three more times. It should stop at 0:30 with the third line highlighted.
3. Choose speed 2 and press Play. It should start at 0:00. The second line should light after about 5 real seconds, the third after about 10, and playback should end after about 15.
4. Choose speed 1.5, then the second line, and reload. Expect 0:10, speed 1.5, the second line, and no sound. Check the page at 360 pixels wide. Rename the audio file and reload. Check for the message, disabled controls, and all three lines.

## Hints

- Let the audio's current time drive the timeline, clock, and transcript.
- A jump can happen while paused, so do not update the screen only during playback.
- Buttons and range inputs already understand many keys.

## Extra challenge

Let users search the transcript and jump to a match.
