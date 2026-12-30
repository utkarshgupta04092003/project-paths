# 18. Accessibility Component Lab

Build a practice page with a menu, tabs, and a dialog that people can use without a mouse.

**Time:** about 10–14 hours

Before you start, you should know how to handle key presses, move focus (where key presses go) from code, and inspect a page with browser developer tools.

## What to build

Build these yourself, without a ready-made widget library. Show a clear focus outline.

- A “File actions” menu: Enter, Space, or Down opens on the first item; Up opens on the last. Arrows wrap around. Home and End jump.
- Choosing a menu item shows “Chose:” and its name; it changes no files. Choosing or pressing Escape closes the menu and focuses its button. Tab or an outside click closes it.
- Three tabs: Left and Right wrap and show that panel at once. Home and End jump. Tab moves from the selected tab into its panel.
- A separate “Rename file” button opens a dialog with that title. Focus its name field. Tab and Shift+Tab stay inside. Block clicks behind it.
- Save rejects a blank name after trimming, or over 40 characters. Cancel and Escape discard changes. Closing returns focus to the opening button.
- Keep the saved file name after reload. Fit a page 360 pixels wide.
- Tell assistive tools (such as screen readers) each control's name, type, and open or selected state.

## Sample content

The file is named `Trip notes`. Menu items are Rename, Duplicate, and Delete.

| Tab | Panel text |
| :--- | :--- |
| Details | Created for the spring walking trip. |
| Sharing | Only you can open this file. |
| History | No changes yet. |

The dialog order is Name, Save, Cancel.

## Build and check

1. Using the keyboard, focus File actions and press Down: Rename. Press Up: Delete. Press Down, then End: Delete. Press Enter; expect “Chose: Delete” and focus on the button. Press Up, then Escape. It should open on Delete, then close.
2. Focus Details. Press Right three times: Sharing, History, Details. Press Left, then Home: History, Details. Each panel must match. Press Tab to reach the Details panel.
3. Open Rename file. Press Shift+Tab to reach Cancel, then Tab to return to Name. Try spaces, then 41 characters; reject both. Press Escape and check the name and focus. Reopen, save `Harbour plan`, and reload. Reopen, type `Other`, and Cancel. The name stays `Harbour plan`.
4. At 360 pixels wide, repeat one action with each component. In the browser's accessibility view, check the menu's open state, selected tab, and dialog name “Rename file”.

## Hints

- Write a key-by-key behaviour list before building.
- Native buttons and dialog elements can do some of the work.

## Extra challenge

Add typing a letter to jump to a menu item.
