# 06. Tab Finder and Tidier

Build a popup that finds open tabs and closes duplicates with an undo. It helps anyone who loses pages among many tabs.

**Time:** about 12–16 hours

Before you start, you should know async functions, arrays and grouping, and how a popup and background script exchange messages.

## What to build

- List tabs from all normal windows, ordered by window ID, then position. Choosing one focuses its window and tab.
- Search: every typed word must appear in the title or address, ignoring case. A blank search shows all.
- Duplicates are `http:` or `https:` tabs with equal addresses after removing the fragment (`#...`).
- Never close a pinned tab. If a group has a pinned tab, close its unpinned ones. Otherwise keep one: the tab active in the current window, else one active elsewhere, else the first in list order.
- Show the number to close and ask for confirmation.
- `Undo` restores the last tidy: addresses (with fragments), windows and positions, without changing the active tab. If a window is gone, use the current one.
- Undo data survives a closed popup or stopped background script.
- Permissions: `tabs` (read titles and addresses of all tabs; Chromium browsers warn about browsing history) and `storage` (keep undo data).

## Sample tabs

`tab.html`:

```html
<!doctype html><meta charset="utf-8">
<script>document.title = new URLSearchParams(location.search).get("t")</script>
```

Open these in order, with no other tabs. Each address follows `http://localhost:8000/tab.html?t=`. Pin tab 1.

| Tab | Window | End of address |
| :--- | ---: | ---: |
| 1 | A | `Maths+notes` |
| 2 | A | `Bus+times` |
| 3 | A | `Maths+notes` |
| 4 | A | `Recipes` |
| 5 | A | `Bus+times#evening` |
| 6 | A | `Maths+homework` |
| 7 | B | `Recipes` |
| 8 | B | `Bus+times` |
| 9 | B | `bus+times` |
| 10 | B | `Recipes&page=2` |
| 11 | B | `Maths+notes` |
| 12 | B | `%3Cb%3EBold%3C%2Fb%3E` |

Open window A first. Make tab 7 active in B, then tab 6 active in A, and use the popup there.

## Build and check

1. Search `bus`: tabs 2, 5, 8, 9. `maths notes`: 1, 3, 11. `page=2`: 10. Blank: all 12. Tab 12 shows `<b>Bold</b>` as plain text. Choosing it focuses window B. Then make tab 7 active again, and return to tab 6.
2. Tidy offers 5 tabs: 3, 4, 5, 8 and 11. After confirming, A holds 1, 2, 6 and B holds 7, 9, 10, 12.
3. Close the popup, reload the extension, reopen and press Undo. All 12 return in their old places, and 6 stays active. Now pin tab 3 and tidy: it offers 4 tabs (4, 5, 8, 11).
4. Confirm, close window B, then Undo. Tabs 4 and 5 return to A; 8 and 11 also appear in A. The manifest lists only `tabs` and `storage`.

## Hints

- Save what you will need before closing anything.
- Restoring in position order keeps later positions correct.

## Extra challenge

Let the keyboard move through results and close the selected tab.
