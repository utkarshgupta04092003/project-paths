# 13. Reliable Voice Memos

Record and replay short practice notes on a phone or through a test audio adapter.

**Time:** about 9–14 hours

Before you start, you should know app lifecycle and local storage.

## What to build

- Request microphone permission when recording begins.
- Finalize a partial recording on interruption.
- Label interrupted clips.
- Permit deletion and clean up files.
- Preserve already saved clips.

## Sample fixture

Use a fake recorder returning durations 4 seconds and 2 seconds, and a test interruption at second 2. A real-device check can record room sound if convenient.

## Build and check

1. Deny permission and confirm no memo or file appears.
2. Grant permission, record the 4-second clip and find it playable.
3. Interrupt the second recording: a 2-second partial clip is available with an interrupted label.
4. Restart and delete the first clip: the remaining list and storage contain only the second.

## Hints

- Use your toolkit's audio session events instead of inferring interruptions from UI state.

## Extra challenge

Add a waveform thumbnail computed off the main thread.
