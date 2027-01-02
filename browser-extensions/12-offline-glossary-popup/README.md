# 12. Offline Glossary Popup

Build an extension that explains a selected word in a small card, using your own word list. It helps anyone reading pages full of unfamiliar terms, with no internet needed.

**Time:** about 8–10 hours

Before you start, you should know content scripts (extension code that runs inside a page), text selection and JSON.

## What to build

- An options page imports a glossary file, replaces the old one and reports accepted entries, rejected entries and dropped aliases (other names). Invalid JSON changes nothing.
- To compare names: lowercase, trim, turn runs of spaces into one, and strip `. , ; : ! ? ( )` from both ends.
- Import in file order. Reject an entry with a blank term or definition, or a term already used by an accepted entry. Drop only the alias if an alias is already used.
- Selecting text shows one card. Look for an exact name first. Otherwise remove one final `s` and look again. If nothing fits, show `No entry for X`.
- Show nothing for an empty selection, over 40 characters, or inside an editable box.
- The card lives in a shadow root (a private area that page styles do not select), with black 14px text. Definitions appear as plain text. Escape or a click outside closes it.
- Permissions: only `storage`, to keep the glossary. The content script matches only `http://localhost/*`.

## Sample glossary and page

```json
[
 {"term":"cache","aliases":["caching"],"definition":"Copies kept for speed."},
 {"term":"API","aliases":["interface"],"definition":"Requests a program accepts."},
 {"term":"bus","aliases":[],"definition":"A shared data path."},
 {"term":"status","aliases":[],"definition":"A task's condition."},
 {"term":"load balancer","aliases":["balancer"],"definition":"Shares requests."},
 {"term":"Cache","aliases":[],"definition":"A second meaning."},
 {"term":"queue","aliases":["line","API"],"definition":"Items waiting in order."},
 {"term":"latency","aliases":["delay"],"definition":""},
 {"term":"  ","aliases":["ghost"],"definition":"No name."},
 {"term":"tag","aliases":[],"definition":"<b>A label</b>"},
 {"term":"class","aliases":[],"definition":"A group."},
 {"term":"delay","aliases":[],"definition":"Time spent waiting."}
]
```

```html
<!doctype html><meta charset="utf-8">
<style>* { color: red !important; font-size: 28px !important; }</style>
<p>The cache and the load
balancer serve the API.</p>
<p>APIs, buses, status, classes.</p>
<p>(Queue), delay; caching. Ghost tag latency.</p>
<p contenteditable="true">Edit the cache.</p>
```

## Build and check

1. Import the glossary: 9 accepted, 3 rejected, 1 alias dropped. Select `cache`: `Copies kept for speed.`
2. `load balancer` gives `Shares requests.` `APIs` gives the API entry, and `status` its own. `buses` and `classes` give `No entry for buses` and `No entry for classes`.
3. Drag over `(Queue),` to get the queue entry. `delay` gives `Time spent waiting.`, `caching` the cache entry, `Ghost` and `latency` no entry. `tag` shows the `<b>` characters, black and small.
4. Escape closes the card. The editable box and the whole first paragraph show none. Restart the browser (in Firefox, reload the extension instead): entries remain. The page at `http://127.0.0.1` shows no card. The manifest (the extension's settings file) lists exactly the permissions above.

## Hints

- Page styles can still be inherited (passed down) into a shadow root. Set your own on the card.
- Keep lookup separate from drawing, so you can test it alone.

## Extra challenge

Add a keyboard shortcut that looks up the current selection and moves focus into the card.
