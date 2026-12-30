# 05. Focus Timer

Build a phone timer that alternates focused work and breaks. It helps a student keep a steady study rhythm, even while using other apps.

**Time:** about 12–16 hours

Before you start, you should know how an app moves to the background, how to save state, how to work with timestamps (exact moments in time), and how to schedule a local notification.

## What to build

- Focus lasts 25 minutes, a short break 5 and a long break 15. Each can be set to 1–60 whole minutes. A new length applies to phases not yet started.
- A long break follows every fourth completed focus session, counted across days. Other focus sessions lead to a short break, and breaks lead to focus.
- Offer Start, Pause, Resume, Reset and Skip. Reset restores the current phase's full time. Skip moves on without counting; a skipped focus leads to a short break.
- A phase completes when its time reaches zero. The next phase waits for Start. A completed focus is counted once, on the local date it was due to end.
- Time stays correct when the screen is off or the app is closed. Notify at the end of a running phase. Pause, Reset and Skip cancel that notification. If permission is denied, show this; the timer still works.
- Test mode freezes the app's clock. You can set it or advance it, and it is saved.
- History shows completed focus sessions per date. A screen reader announces phase changes, not every second.

## Sample run

Use test mode, starting at 14 June 2027, 09:00:00, with the default lengths.

## Build and check

1. Start focus and advance 10 minutes: 15:00 remains. Pause and advance 5 minutes: still 15:00. Resume and advance 14:59: 00:01 remains. Advance 1 second. The count is 1 and a 05:00 short break is ready.
2. Start the break and advance 5 minutes. Start focus and advance 2 hours. Only one session is added, and a short break is ready. Complete that break, a focus, another short break and a fourth focus. The count is 4 and a 15:00 long break is ready.
3. Finish the long break. Start focus, advance 10 minutes, then Reset: 25:00 and count 4. Skip: a short break, count still 4. Skip again. Set focus to 1 minute and the clock to 23:59:30 on 14 June. Start and advance 1 minute. History shows 4 on 14 June and 1 on 15 June. A short break follows.
4. Turn test mode off and set focus to 5 minutes. Skip the break, start focus, force-close, wait 2 real minutes and reopen: about 03:00 remains. Rotate the phone; the time does not reset. Close the app and wait for one notification. Then deny permission and check the message.

## Hints

- Save when a running phase ends. Do not rely on a counter that ticks every second.
- A paused timer needs the remaining time instead.
- Reopening must not count the same finished phase again.

## Extra challenge

Let the student tag sessions by subject and show the total minutes for each tag.
