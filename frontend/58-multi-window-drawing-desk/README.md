# 58. Multi-Window Drawing Desk

Before you start, you should know how to build a larger web interface and check its speed in browser tools.

## What to build

Keep a canvas and its controls in sync across two browser windows.

## Sample setup

Open a canvas in one window and its color controls in another window on the same browser.

## Build and check

1. Change color in the controls and draw in the canvas. The new stroke should use that color.
2. Undo a stroke in either window and check that both show the same drawing state.
3. Close and reopen the controls. Restore current values without resetting the canvas.

## Hints

- Send small changes between windows and load a snapshot for new windows.

## Extra challenge

Let a third window show a read-only preview.
