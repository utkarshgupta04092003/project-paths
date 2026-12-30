# 16. Static Site Assembly Tool

Build a tool that joins page files and shared layouts into HTML pages, rebuilding only what changed. It helps someone keep a small website consistent.

**Time:** about 11–15 hours

Before you start, you should know basic HTML, text templates, recursion (a function that calls itself) and file hashing (making a fingerprint of contents).

## What to build

- `sitegen SRC OUT [--dry-run]` turns each `pages/NAME.page` into `OUT/NAME.html`. A page is `title:` and `layout:` lines, a blank line, then the body.
- In a layout, `{{> x}}` inserts `partials/x.html`, a shared piece that may include others. Then insert `{{title}}` and `{{content}}` once; their text is not expanded again.
- Read CRLF as LF and drop each file's final line break, before fingerprinting too. Output uses LF and ends with one.
- Save fingerprints in `OUT/.sitegen.json`. Rebuild a page if its file, layout or any partial used has changed, or its output is gone.
- Delete outputs of removed pages, but never files the tool did not make.
- Every run checks every page. For `missing layout`, `missing partial` or `include cycle`, print `error NAME: REASON`, keep its old output and record, and continue.
- Print `build X.html` and `delete X.html` lines by name, then `B built, D deleted, U unchanged`. A dry run says `to build` and `to delete`, and writes nothing.
- Exit with 0 on success, 1 for page errors, 2 for bad usage or a missing `SRC`.

## Sample site

`layouts/main.html`:

```html
<title>{{title}}</title>
{{> header}}
<main>
{{content}}
</main>
```

`layouts/plain.html` holds the `<title>` line and `{{content}}`. `partials/header.html` is `<header>{{> logo}}</header>`, `logo.html` is `<b>Acorn</b>`, and `unused.html` is `<p>unused</p>`.

`pages/intro.page`:

```text
title: Intro
layout: main

<p>Welcome to Acorn.</p>
```

Add `faq` and `team` with layout `main`, and `credits` and `legal` with `plain`. Titles are the capitalised names. The body of `faq` is `<p>Write {{title}} here.</p>`; other bodies are any one line.

## Build and check

1. Build: `5 built, 0 deleted, 0 unchanged`. `intro.html` is:

   ```html
   <title>Intro</title>
   <header><b>Acorn</b></header>
   <main>
   <p>Welcome to Acorn.</p>
   </main>
   ```

   `faq.html` still shows `{{title}}` in its body. Run again: 5 unchanged.

2. Change the `faq` body. A dry run prints `build faq.html` and `1 to build, 0 to delete, 4 unchanged`; then build it. Saving every source with CRLF, or editing `unused.html`, builds nothing.
3. Change `logo.html`: `faq`, `intro`, `team` rebuild. Change `plain.html`: `credits`, `legal` rebuild.
4. Remove `credits.page` and add your own `OUT/notes.html`: `0 built, 1 deleted, 4 unchanged`, and `notes.html` stays. Add `{{> header}}` inside `logo.html`: three `include cycle` errors, `0 built, 0 deleted, 1 unchanged`, exit code 1. Undo that edit: 4 unchanged.

## Hints

- Collect each page's dependencies while expanding its layout.
- Remember which partials you are already inside.

## Extra challenge

Add a shared navigation list of all titles, and rebuild the right pages when it changes.
