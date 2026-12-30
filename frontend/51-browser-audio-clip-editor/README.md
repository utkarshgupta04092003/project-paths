# 51. Browser Audio Clip Editor

Build an editor that helps a podcast volunteer cut one good part out of a speech recording, soften its edges, and save it as a new file.

**Time:** about 20–30 hours

Before you start, you should know how to read a local file in the browser, draw on a canvas, and handle audio as samples (the numbers that describe the sound, many thousands per second).

## What to build

- Load a local WAV file. Show its length and a waveform (a picture of loudness over time) with the selection marked. A file that cannot be read gets a message and leaves the current clip unchanged.
- Set the selection's start and end in seconds, to two decimals. Move a value below 0 to 0, and one beyond the clip to its end. Then reject a selection shorter than 0.10 seconds and keep the old one.
- Set fade-in and fade-out from 0 to 2 seconds. Reject any change that makes the two fades together longer than the selection.
- Play just the selection, with its fades, then stop.
- Export a mono, 16-bit WAV at the source's sample rate, with the simple 44-byte header.
- Save the selection and fades across reloads. The audio is not saved, so ask for the file again.
- Support keyboard use. Up and Down arrows change a focused time by 0.10 seconds. Everything must fit at 360 pixels wide.

A fade changes volume in a straight line. Count samples from 0. With F samples of fade-in, multiply sample n by n ÷ F while n is below F. For fade-out, multiply each of the last F samples by (samples after it) ÷ F.

## Sample audio

Generate `test.wav` in code: mono, 16-bit, 48,000 samples per second, exactly 10 seconds. Write 48 samples of +16384, then 48 of −16384, and repeat. It sounds like a steady buzz.

To judge results by ear, also record yourself counting to ten.

## Build and check

1. Load `test.wav`. It should show 10.00 seconds. Select 2.00 to 6.00 and play it. Sound should stop after four seconds.
2. Export with no fades. The file should hold 192,000 samples and be 384,044 bytes. Its first and last samples should have size 16384 (ignoring the sign).
3. Set both fades to 0.50 and export. Sizes should be: sample 0, zero; sample 12,000, 8192; sample 96,000, 16384; sample 179,999, 8192; sample 191,999, zero. Allow a difference of 1.
4. Enter end 12. It should become 10.00. Enter start 11: it moves to 10, so reject it and keep 2.00. Enter end 2.80: reject it because the fades total 1.00 second. Load a text file renamed to `.wav` and check the message. Reload, check for 2.00, 10.00 and both fades 0.50, then choose `test.wav` again. Repeat one edit and export using only the keyboard, at 360 pixels wide.

## Hints

- Store one selection in seconds. Preview, drawing and export should all read it.
- Browser audio decoders may change the sample rate. Check what you get back.
- Build the faded samples once, then use them for both playing and saving.

## Extra challenge

Let users undo and redo several edits before exporting.
