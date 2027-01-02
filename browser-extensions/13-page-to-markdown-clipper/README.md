# 13. Page to Markdown Clipper

Build an extension that turns the current page into clean Markdown (plain text with simple marks for formatting). It helps students keep notes from articles without menus and adverts.

**Time:** about 10–14 hours

Before you start, you should know the DOM (the page as a tree of elements), recursion and basic Markdown.

## What to build

- The toolbar button opens a popup with the result in a text box and a Copy button. Permissions: only `activeTab` (read this tab after a click) and `scripting` (run the reader).
- Read `main`, or `body` if there is none. Skip `nav`, `aside`, `script`, `style`, `button`, hidden elements and empty blocks.
- Put one blank line between blocks. Collapse and trim spaces after skipping, except in `pre`.
- Headings use `#`. Lists use `-` or numbers, honouring `start`. Indent a nested list by the parent marker's width. Quotes start each line with `> ` (`>` if blank). `pre` becomes a fenced block with its language.
- Tables use `| a | b |` rows; the first is the header, followed by `| --- | --- |`. An empty cell is two spaces.
- Use `**`, `*` and backticks for strong, emphasis and code. Move edge spaces outside the marks. `br` becomes `\` and a new line.
- Links and images use full addresses. Skip empty links and images without alt text. `javascript:` links keep only their text.
- Outside code, put `\` before `` \ * _ ` [ ] ``, before `|` in cells, before a block's first `#`, `-` or `+`, and before the dot if a block starts with a number and a dot.

## Sample page

Serve it on port 8000.

```html
<!doctype html><meta charset="utf-8">
<nav><a href="/">Home</a></nav>
<main>
<h1>Bread   notes</h1>
<p>Use <strong>warm </strong>water, <em>never</em> boiling.
See <a href="flour.html">the <code>T55</code> page</a>.</p>
<p>2024. A year for rye_flour [5*].</p>
<p hidden>Draft.</p><p>   </p>
<ol start="3"><li>Mix</li><li>Rest
<ul><li>30 minutes</li><li>covered</li></ul></li></ol>
<blockquote><p>Slow is fine.</p><p># not a heading</p></blockquote>
<pre><code class="language-text">flour  500
water  *350*</code></pre>
<table><tr><th>Item</th><th>Note</th></tr>
<tr><td>Salt</td><td>fine | coarse</td></tr>
<tr><td>Yeast</td><td></td></tr></table>
<p><img src="img/loaf.png" alt="A loaf"> <img src="x.png" alt=""> <a href="javascript:void(0)">Print</a><br><a href="#top"></a>Done</p>
<aside>Advert</aside>
</main>
```

## Build and check

1. Headings and paragraphs: the output starts with these lines.

````markdown
# Bread notes

Use **warm** water, *never* boiling. See [the `T55` page](http://localhost:8000/flour.html).

2024\. A year for rye\_flour \[5\*\].
````

2. Add lists and quotes. Next comes:

````markdown
3. Mix
4. Rest
   - 30 minutes
   - covered

> Slow is fine.
>
> \# not a heading
````

3. Add code and tables:

````markdown
```text
flour  500
water  *350*
```

| Item | Note |
| --- | --- |
| Salt | fine \| coarse |
| Yeast |  |
````

4. The output ends as below. Copy gives the same text. No Home, Draft or Advert appears. A browser settings page shows `Cannot clip this page`. The manifest has exactly the two permissions, no host permissions (standing site access) and no `content_scripts`.

````markdown
![A loaf](http://localhost:8000/img/loaf.png) Print\
Done
````

## Hints

- Give each element type its own small function that returns text.
- Escape page text before adding your own marks.

## Extra challenge

Clip only the selected part of the page.
