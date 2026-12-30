# 20. Browser Notebook With History

Build a notebook that helps a writer undo recent typing and bring back earlier drafts.

**Time:** about 14–18 hours

Before you start, you should know how to handle text input, use timers, keep a history of values, and save data in the browser.

## What to build

- Let users switch between two notes. Each has its own text, undo history, and saved versions.
- Group typing into one undo step until 1 second without typing. Saving a version, switching notes, or leaving the text box also ends a group.
- Provide Undo and Redo; Ctrl+Z (Command+Z on Mac) also undoes. Disable unavailable buttons. A new edit after Undo clears Redo.
- “Save version” adds a numbered copy. If it matches the newest version, say “Nothing changed”.
- Restoring a version changes the current text as one undo step. Keep every version.
- Autosave current text after 3 seconds without changes. Show “Saved” when both notes are stored, otherwise “Unsaved”. While unsaved, warn before leaving. Do not save during page closing.
- Save versions immediately. Reload restores the open note and saved text, but clears undo history.
- Controls must work with a keyboard and fit 360 pixels wide.

## Sample notes

| Note | Starting text | Version 1 |
| :--- | ---: | ---: |
| Trip | Draft | Draft |
| Shopping | Milk | Milk |

Trip opens first.

## Build and check

1. In Trip, type ` one` after `Draft`, wait 2 seconds, and save version 2. Select all, type `Final` without long pauses, and wait 2 seconds. Undo gives `Draft one`; Undo again gives `Draft`. Redo twice to return to `Final`.
2. Save version 3. Save again and check for “Nothing changed”. Restore version 1: `Draft`, with three versions. Undo to `Final`. Type `!`; Redo should be disabled.
3. Switch to Shopping. It should show `Milk` with Undo disabled. Type ` and rice`. Switch to Trip, Undo to `Final`, and return to Shopping: `Milk and rice`.
4. Wait for “Saved” and reload. Shopping opens with that text; Undo is disabled. In Trip, find `Final` and three versions. Type ` two` and reload immediately. Cancel at the warning, wait for “Saved”, and reload: `Final two`. Using only the keyboard, restore version 2 and expect `Draft one`. Check the page at 360 pixels wide.

## Hints

- Versions and undo steps are separate lists with different jobs.
- Restart the pause timer after each change.
- Text boxes have their own undo, which may conflict with yours.

## Extra challenge

Let users give important versions a name.
