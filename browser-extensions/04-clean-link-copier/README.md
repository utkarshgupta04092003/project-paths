# 04. Clean Link Copier

Build a right-click tool that copies a link without its tracking parts. It helps people share short, honest links.

**Time:** about 7–10 hours

Before you start, you should know the parts of a URL (host, path, query parameters and fragment), promises and extension messages.

## What to build

- Add context menu (right-click) items: `Copy clean link` and `Copy as Markdown` on links, and `Copy clean page address` on pages.
- If the host is `localhost`, the path is `/out` and it has a `url` parameter, decode that value and use it instead (at most 3 times).
- Then accept only `http:` and `https:`. Otherwise copy nothing and show badge `!`. Success shows `OK`.
- Remove parameters whose names start with `utm_` or equal `fbclid` or `gclid`, ignoring case. An options page saves extra names.
- Keep other parameters exactly: order, repeats and encoding. Drop empty pieces between `&`, and a `?` with nothing after it. Keep the fragment.
- Markdown is `[text](address)`. Join spaces in the link text, put `\` before `[` and `]`, and write `(` and `)` in the address as `%28` and `%29`.
- Permissions: `contextMenus` (menu), `activeTab` and `scripting` (act on the clicked page), `clipboardWrite` (copy) and `storage` (extra names).

## Sample page

`links.html`:

```html
<!doctype html><meta charset="utf-8">
<p><a href="/a?id=7&utm_source=news&utm_medium=email">L1</a>
<a href="/a?utm_campaign=x">L2</a>
<a href="/s?q=red%20shoes&UTM_Source=ad&q=blue+hat#reviews">L3</a>
<a href="/p?flag&fbclid=abc&empty=&&ref=home">L4</a>
<a href="/out?url=http%3A%2F%2Flocalhost%3A8000%2Fa%3Fid%3D9%26gclid%3Dzz">L5</a>
<a href="mailto:club@example.test">L6</a>
<a href="/w_(1)?utm_id=3">Notes [draft]</a>
<a href="/u?utm=1&myutm_x=2">L8</a>
<a href="/out?url=javascript%3Aalert(1)">L9</a>
<a href="/out">L10</a></p>
<textarea rows="5" cols="80"></textarea>
```

## Build and check

Paste into the textarea to read each result. `H` means `http://localhost:8000`.

1. Clean L1, L2 and L3: `H/a?id=7`, `H/a` and `H/s?q=red%20shoes&q=blue+hat#reviews`.
2. L4, L5, L8 and L10: `H/p?flag&empty=&ref=home`, `H/a?id=9`, `H/u?utm=1&myutm_x=2` and `H/out`. L6 and L9 show `!` and leave the clipboard unchanged.
3. Copy `Notes [draft]` as Markdown: `[Notes \[draft\]](H/w_%281%29)`, with `H` written in full. On `links.html?utm_source=x#top`, the page item copies `H/links.html#top`.
4. Add `ref` in options. L4 gives `H/p?flag&empty=`. Reload the extension and page: each menu item appears once, and `ref` is still removed. The manifest lists exactly the five permissions.

## Hints

- Rebuilding a query with `URLSearchParams` changes some encodings.
- The browser may not give you the link's text; you may need to find it in the page.
- A Chromium background script may be unable to write to the clipboard. The page can.

## Extra challenge

Copy all links inside the selected text as a cleaned Markdown list, without repeats.
