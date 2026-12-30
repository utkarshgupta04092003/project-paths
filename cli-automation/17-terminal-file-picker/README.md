# 17. Terminal File Picker

Select a path from a sandbox with a keyboard-driven picker.

**Time:** about 10–14 hours

Before you start, you should know directory lists and terminal input.

## What to build

- Sort directories before files, then alphabetically.
- Keep selection within visible rows.
- Retain the selected item when resizing.
- Print a single chosen path in non-interactive output.

## Sample fixture

Sandbox root lists docs/, src/, a.txt, z.txt. docs contains readme.txt. Start with height 3 and first item selected.

## Build and check

1. Move down twice and confirm a.txt is selected and viewport includes it.
2. Resize to height 1 and confirm a.txt stays visible and selected.
3. Return to docs, enter it and select readme.txt. Print docs/readme.txt in portable form.
4. Cancel another run: output no path and return status 1.

## Hints

- Track selection and scroll offset separately.

## Extra challenge

Add a text filter while preserving selection when possible.
