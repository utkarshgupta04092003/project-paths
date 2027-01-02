# 17. Keyboard Command Palette

Build a search box that appears over a page and runs browser actions without the mouse. It helps people who work by keyboard.

**Time:** about 12–16 hours

Before you start, you should know keyboard events, focus and messages between extension parts.

## What to build

- `Alt+Shift+K`, set through the manifest's `commands`, opens or closes the palette. Up and Down move with wraparound, Enter runs, Escape closes and restores focus.
- Commands: Close tab, Close other tabs (keep pinned ones), Copy page address, Copy page title, Duplicate tab, New tab, Reload page, Scroll to top, Scroll to bottom, Pin or Unpin tab, Mute or Unmute tab, and `Switch to: TITLE` for each other tab in the window. Show only the Pin and Mute action that applies.
- A command matches if the typed characters appear in its name in order. Ignore case and typed spaces.
- Rank: name starts with the query; then a word starts with it; then the name contains it; then all other matches. Within a rank, more-used commands come first, then alphabetical order. Count successful runs. Never count tab switching.
- Show `No matching command` when nothing matches. A chosen tab that has gone shows `That tab is gone`.
- Insert titles as text. Keys typed in the palette must not reach the page's `document` listeners.
- The background script accepts only known commands.
- Permissions: `activeTab` and `scripting` (show the palette after the shortcut), `tabs` (other tabs' titles) and `storage` (use counts).

## Sample pages

Make `one.html` as below, and `two.html` and `three.html` with only the titles `Cat facts` and `Top ten`. Open them in one window with no other tabs.

```html
<!doctype html><meta charset="utf-8"><title>Home</title>
<input value="focus me"><p id="n">0</p>
<div style="height:3000px">Long page</div>
<script>
let keys = 0;
document.addEventListener('keydown', () => n.textContent = ++keys);
</script>
```

## Build and check

Open `one.html`. Start with no saved use counts.

1. With an empty query there are 13 commands, alphabetical, from `Close other tabs` to `Switch to: Top ten`. Escape returns focus to the input. The page's key count does not rise while you type in the palette.
2. Query `ta`: Close other tabs, Close tab, Duplicate tab, Mute tab, New tab, Pin tab, Switch to: Cat facts. Query `cpt`: Copy page title, Switch to: Top ten. Query `zz`: no match.
3. Query `to`: Scroll to bottom, Scroll to top, Switch to: Cat facts, Switch to: Top ten. Run Scroll to top. Query `to` now lists it first, also after a browser restart (in Firefox, reload the extension instead).
4. Query `pin`: only Pin tab. Run it, reopen, and `pin` shows only Unpin tab. Close other tabs closes both other pages. On a browser settings page the shortcut causes no errors. The manifest lists exactly the four permissions.

## Hints

- Keep matching and ranking as one function with no browser calls.
- Decide which commands the page can do and which need the background script.
- If the shortcut is taken, assign it on the browser's extension shortcuts page.

## Extra challenge

Highlight the matched letters in each result.
