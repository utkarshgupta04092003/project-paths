# 20. Side Panel Research Board

Build a board beside the page that collects quotes with their sources. It helps students research without copying into a separate document.

**Time:** about 14–18 hours

Before you start, you should know context menus (right-click menus), extension storage and change events.

## What to build

- "Save to board" on selected text adds a clip with address and page title at the top. Collapse spaces, trim, ignore blanks and keep at most 300 characters.
- The same text from the same address (ignoring `#part`) is not added again. The same text elsewhere is added, and each copy shows `also on N other pages`.
- Clips can have a note and up to 5 tags. Split tags at commas, lowercase, trim, turn inner spaces into `-` and remove repeats.
- Search requires every word in text, note or title, ignoring case. `#word` requires that exact tag.
- Delete offers Undo to the same position. Move up and down buttons reorder; disable them during search. Export the list as Markdown.
- Panels in all windows update without reload. An outside change must not erase a note being typed.
- Use a side panel, Firefox's sidebar, or else an extension page.
- Permissions: `sidePanel` (Chromium only), `contextMenus`, `activeTab` (page title) and `storage`.

## Sample pages

```html
<!-- bread.html -->
<!doctype html><meta charset="utf-8"><title>Bread notes</title>
<p>Wet dough needs a long, slow proof.</p>
<p>Salt slows the yeast.</p>
<p>Steam helps the crust.</p>
<p>A hot   stone
gives lift.</p>
<p>&lt;img src=x onerror=alert(1)&gt;</p>
<p id="long"></p>
<script>long.textContent = '0123456789'.repeat(35);</script>
```

```html
<!-- oven.html -->
<!doctype html><meta charset="utf-8"><title>Oven notes</title>
<p>Steam helps the crust.</p>
<p>Preheat for 45 minutes.</p>
```

## Build and check

Save whole paragraphs.

1. From bread: Wet, Salt, Steam. From oven: Steam, Preheat. Then save Salt from `bread.html#top` and A hot stone from bread. There are 6 clips: stone, Preheat, oven Steam, bread Steam, Salt, Wet. Only the Steam clips say `also on 1 other page`.
2. Tag Wet `Dough, dough , Long Proof`, bread Steam `crust, steam`, oven Steam `oven, steam`, Preheat `oven`. Note Salt `ask about dough`. Wet has `dough`, `long-proof`. `dough` finds Salt, Wet. `#proof` finds nothing. `oven` finds Preheat, oven Steam. `STEAM #crust` finds bread Steam.
3. Delete oven Steam: the other mark vanishes. Undo restores position three and both marks. Move Wet up: it is above Salt. Export follows this order.
4. Open two windows with panels: saving in one updates both. Restart the browser (in Firefox, reload the extension instead): order, notes and tags remain. Save the last two paragraphs: one appears as literal text, the other has exactly 300 characters. The manifest lists the permissions above.

## Hints

- Keep one stored copy of the board. Each panel only displays it.
- Only one part should write changes, so two quick saves cannot overwrite each other.

## Extra challenge

Add several named boards.
