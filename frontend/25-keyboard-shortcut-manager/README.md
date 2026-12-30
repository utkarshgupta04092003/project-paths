# 25. Keyboard Shortcut Manager

Build a settings page that helps people choose their own keyboard shortcuts and avoid two actions sharing one.

**Time:** about 10–14 hours

Before you start, you should know how to read key presses and modifier keys (Ctrl, Alt, Shift), manage focus (where key presses go), and save settings in the browser.

## What to build

- Provide three actions. Find opens a panel with a text box, and Escape closes it. Save adds 1 to a counter that starts at zero on each load. Next item moves a highlight through Apple, Banana, Cherry, then back to Apple.
- A Change button records the next shortcut: a letter or digit, with any mix of modifiers. Modifiers alone keep waiting. Escape cancels. Tab cancels and moves on. Other keys show a message and keep waiting.
- A shortcut must match exactly. Holding it down runs the action once. On a Mac, treat Command as Ctrl.
- If another action has the new shortcut, offer “Keep” (change nothing) or “Move” (the other action becomes “Not set”). No action runs while recording or choosing.
- Each action has an “Allow while typing” checkbox. When unticked, it does not run while a text box has focus. When a shortcut runs, stop the browser's own response.
- Save shortcuts and checkboxes across reloads. Unreadable saved data restores the defaults. A Reset button does too.
- Support keyboard use and a width of 360 pixels without sideways scrolling.

## Sample actions

Include an empty Notes text box for testing.

| Action | Default shortcut | Allow while typing |
| :--- | ---: | ---: |
| Find | Ctrl+Shift+F | No |
| Save | Ctrl+S | Yes |
| Next item | J | No |

## Build and check

1. With Apple highlighted, press J four times. You should see Banana, Cherry, Apple, Banana. Press Ctrl+S and check for “Saves: 1” and no browser save window. Open Find with Ctrl+Shift+F, then close it with Escape.
2. In Notes, type `j`. It should appear, and Banana should stay highlighted. Press Ctrl+S for “Saves: 2”. Ctrl+Shift+F should not open Find. Tick its checkbox, return to Notes, and check that it now opens. Close it.
3. Change Save and press Ctrl+Shift+F. Choose Keep and check that nothing changed. Try again and choose Move. Find should say “Not set”. With focus on a button, press Ctrl+Shift+F for “Saves: 3”. Ctrl+S should no longer add a save.
4. Change Next item and press F2. Expect a message, then press Escape. It should remain J. Reload. Check for the moved shortcut, Find not set and still ticked, and zero saves. Using only the keyboard, press Reset and check the defaults. View at 360 pixels wide.

## Hints

- Turn every key press into one standard text form before comparing. Shift can change a letter's case.
- Handle all shortcuts in one place.

## Extra challenge

Let users export their shortcuts as text and load them again, rejecting conflicting files.
