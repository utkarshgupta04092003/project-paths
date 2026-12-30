# 37. Video Subtitle Editor

Build a caption editor that helps a video maker write subtitles and time them against the picture.

**Time:** about 12–16 hours

Before you start, you should know how to play a video on a web page, read its current time, handle a form, and save data in the browser.

## What to build

- Let users choose a local video, play, pause and jump to a typed time. Do not upload it.
- Add, edit and delete captions, listed by start time. Show “No captions yet” for an empty list.
- Show a caption when the video time is at or after its start and before its end. This applies while playing, paused and jumping.
- Use seconds with one decimal place. A start must be at least 0, the end later than the start, and the end no later than the video's length.
- Reject blank text, text over 80 characters and overlapping captions. One may start exactly when another ends. A rejected edit keeps the old caption and explains why.
- Offer buttons that copy the current time into the start or end field.
- Save captions across reloads. The user may choose the video again.
- Support keyboard use. Space plays or pauses, except while typing or using another control. At 360 pixels wide, nothing may scroll sideways.

## Sample video and captions

Record at least 30 seconds of yourself counting aloud, about one number each second. Keep it under 34 seconds. A phone or webcam is enough.

Load these captions on the first visit only:

| Caption | Start | End |
| :--- | ---: | ---: |
| Hello and welcome. | 1.0 | 5.0 |
| Today we plant seeds. | 8.0 | 12.0 |

## Build and check

1. Show the video and captions. Jump to 0.9, 1.0, 4.9, 5.0 and 8.0 seconds. Expect: none, first, first, none, second. Play through once and watch both captions appear and disappear.
2. Change the second caption to 10.0–14.0. At 8.0 expect none, at 10.0 and 13.9 the second, and at 14.0 none.
3. Try ending the second at 9.0, then starting it at 4.0. Both edits should be rejected. Change its start to 5.0; this is allowed. Try blank text, 81 characters, and an end of 35.0. All should be rejected, leaving 5.0–14.0 with its original text.
4. Using only the keyboard, add “Goodbye.” at 14.0–16.0 and delete the first caption. Reload and choose the video. Two captions should remain, starting at 5.0 and 14.0. Check the page at 360 pixels wide. Delete both, reload, and check for “No captions yet”.

## Hints

- Keep times as numbers and format them only for display.
- Choose what to show from the current time, not from timers started in advance.
- Check a proposed caption against all others before replacing the old one.

## Extra challenge

Export captions in a standard subtitle format, such as WebVTT, and open them again.
