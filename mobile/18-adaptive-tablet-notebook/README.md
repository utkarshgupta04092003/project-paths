# 18. Adaptive Tablet Notebook

Build a two-pane notebook that still works one screen at a time on a phone.

**Time:** about 11–16 hours

Before you start, you should know navigation and responsive layout.

## What to build

- Use a stack below 700 logical pixels and two panes at or above 700.
- Preserve selected item on resize.
- Keep an unsaved draft attached to its item.
- Provide an empty selection state.

## Sample fixture

Three note titles Oak, Ash and Pine. Test widths 390 and 820 and draft text draft oak.

## Build and check

1. At 390 choose Oak and see its detail as a separate screen.
2. Enter draft oak, resize to 820 and see Oak selected with the draft intact.
3. Choose Pine and verify its text does not include Oak's draft. Return to Oak: the draft remains.
4. Resize to 390 and use back: the note list is visible and the draft remains when opening Oak again.

## Hints

- Keep editor state separate from layout-specific navigation.

## Extra challenge

Add keyboard navigation when a hardware keyboard is connected.
