# 13. Reliable Voice Memos

Build a phone app that records short voice notes and keeps them safe when something goes wrong. It helps someone practising a speech avoid losing a take.

**Time:** about 10–14 hours

Before you start, you should know how to ask for a permission, save and delete files, and react when the app leaves the screen.

## What to build

- Ask for microphone permission at the first **Record** tap, not at launch. If denied, explain, offer a way to settings and keep old memos playable.
- Record, stop, play and delete. A saved memo shows its number and length. Name memos `Memo 1`, `Memo 2` and so on. Give the number when saving, and never reuse it.
- An interruption (another use of audio, such as a call) or leaving the app ends the recording. Save what exists and label it **Interrupted**. It does not resume.
- Discard recordings shorter than 1 second. One memo may last 60 seconds. All memos together may last 120 seconds. Stop and save at either limit. When storage is full, Record shows **Storage full**.
- Starting a recording stops playback.
- If the app is killed while recording, delete the unfinished file at next launch and say **Last recording was lost**.
- Add a test mode with a fake recorder: it writes 1,000 bytes per recorded second. Buttons advance time, choose Allow or Deny, and trigger an interruption. A test screen counts memos, audio files and bytes. Test mode stays on after restart.

## Sample run

Start with no memos, in test mode. "+10" means advance ten seconds. All steps follow in order.

## Build and check

1. Tap Record and choose Deny: no memo, no file, an explanation. Choose Allow, record, +4, stop. `Memo 1` lasts 4 seconds. There is 1 file of 4,000 bytes. Press play.
2. Record: playback stops. +2, interrupt: `Memo 2`, 2 seconds, Interrupted. Record and stop at once: nothing is added. Record, +10, go to the home screen and return: `Memo 3`, 10 seconds, Interrupted.
3. Record, +60: `Memo 4` saves itself at 60. Record, +30, stop: `Memo 5`. Record, +20: `Memo 6` stops itself at 14 seconds. Record again: Storage full. The test screen shows 6 memos, 6 files, 120,000 bytes.
4. Delete Memo 1 and Memo 6: 4 files, 102,000 bytes. Record, +5, then kill the app while it is still on screen, using your code editor's Stop button or a computer command, not the app switcher. Reopen. The lost message shows. Memos 2–5 remain, with 4 files and 102,000 bytes. Record, +1, stop: it is `Memo 7`, and the total is 103,000 bytes.

Then switch test mode off. On an emulator or simulator that can use your computer's microphone, record and play a short memo. Optional: on a real phone, call it during a recording.

## Hints

- Treat Stop, interruption and a reached limit as one "finish" action with a different label.
- Phone systems report interruptions in different ways. Read your toolkit's audio documentation early.
- Decide which record owns each file, then anything unowned can be removed.

## Extra challenge

Draw a simple loudness picture for each memo without freezing the screen.
