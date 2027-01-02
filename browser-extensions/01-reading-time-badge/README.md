# 01. Reading Time Badge

Build an extension that shows, on its toolbar icon, how many minutes a page takes to read. It helps a reader decide whether to read now or later.

**Time:** about 5–8 hours

Before you start, you should know basic HTML and JavaScript. The browser decides the language here. Load the extension as the category page explains.

## What to build

- A content script (code that runs inside a page) on `http://localhost/*` counts words and tells the background script, which sets the badge (small text on the icon) for that tab only.
- Count visible text inside `<main>`, or inside `<body>` if there is none. Skip `nav`, `aside`, `footer`, buttons and anything hidden by CSS or `hidden`.
- A word is a run of characters without spaces or line breaks that has at least one letter or digit. Formatting inside a word does not split it.
- Minutes are words ÷ 200, rounded up. No words means no badge. Above 99 show `99+`.
- The icon's tooltip reads `N words`.
- Recount when the page adds text.
- `permissions` is empty; only the content script's match gives page access.

## Sample pages

`count.html`, where `?n=` chooses the number of words:

```html
<!doctype html><meta charset="utf-8"><main id="m"></main>
<script>m.textContent = "word ".repeat(new URLSearchParams(location.search).get("n"))</script>
```

`garden.html`:

```html
<!doctype html><meta charset="utf-8">
<style>.gone{display:none} .ghost{visibility:hidden}</style>
<nav>Home About Contact</nav>
<main>
<h1>Garden notes</h1>
<p>Water the seeds at 7.30 — not at noon.</p>
<p>The wa<b>ter</b>ing can isn't full.</p>
<ul><li>basil</li><li>mint</li></ul>
<aside>Buy our new hose</aside>
<p class="gone">Old draft</p>
<p hidden>Secret plan</p>
<p class="ghost">Invisible ink</p>
<p>* * *</p>
<button id="more">Load more</button>
</main>
<footer>Garden Club</footer>
<script>
more.onclick = () => {
  const p = document.createElement("p");
  p.textContent = "leaf ".repeat(200);
  more.before(p);
};
</script>
```

## Build and check

1. Badge `count.html`. For `n` = 0, 1, 200, 201, 19800 and 19801 the badge is empty, `1`, `1`, `2`, `99` and `99+`.
2. Count `garden.html`: the tooltip says `17 words` and the badge is `1`. Delete the `<main>` and `</main>` tags and reload: still 17. Put them back.
3. Press Load more: `217 words`, badge `2`. Press again: `417 words`, badge `3`.
4. Open `count.html?n=201` in one tab and `garden.html` in another, and reload both. Switching tabs shows `2` and `1`. A new blank tab has no badge. The extensions page lists no errors (ignore a Chromium warning about `background.scripts`), and `manifest.json` asks for no permissions.

## Hints

- The browser already knows which text is displayed. Compare `innerText` with `textContent`.
- A copy of the page that is not on screen loses the effect of CSS.
- A `MutationObserver` reports page changes.

## Extra challenge

Add an options page that saves a different reading speed and updates open tabs.
