# 05. Offline Field Journal

Build a web journal for someone taking notes on a walk where internet access can disappear. The journal stays on the device.

**Time:** about 8–12 hours

Before you start, you should know how to save data in the browser and use the browser's developer tools.

## What to build

- Let users add, edit, and remove notes. Each note has a title, a date, and a short observation.
- Save notes on the device. Require a title and an observation before saving.
- After the first successful online visit, let the page reopen offline. Users should still be able to read, add, edit, and delete notes.
- Show when the browser reports that it is offline. If a local save fails, explain the problem and keep the text in the form.
- Serve the project from a local development server while testing.

## Sample notes

| Date | Title | Observation |
| --- | --- | --- |
| 2026-06-12 | Canal path | Saw three ducks near the footbridge. |
| 2026-06-13 | Park gate | The trail marker is missing. |

## Build and check

1. Open the journal online. Add Canal path and reload. The note should remain.
2. Go offline using the browser's developer tools and reload. Check that the journal still opens and shows the note.
3. While offline, add Park gate, edit its observation, and delete Canal path. Reload again. Only Park gate should appear, with the edited text.
4. Go back online and reload. Check that the notes are the same. Try saving with a blank observation and check that the journal explains what to fix.

## Hints

- The page files and the user's notes are separate. The browser needs both to use the journal offline.
- Look up service workers. They let the browser serve a saved copy of your page when the network is unavailable.

## Extra challenge

Add an export and import option so someone can move their notes to another device. Show an error for an unreadable import and keep the current notes.
