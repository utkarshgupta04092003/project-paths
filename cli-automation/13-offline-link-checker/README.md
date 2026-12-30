# 13. Offline Link Checker

Build a tool that finds broken links in a website folder before it is published. It helps site owners catch mistakes without going online.

**Time:** about 9–13 hours

Before you start, you should know relative paths (paths that start from the current file's folder), basic HTML, and how to use an HTML parser (a library that reads tags).

## What to build

- `linkcheck SITE [--orphans]` reads every `.html` file at any depth and checks `href` on `<a>` and `src` on `<img>`. Ignore comments.
- A link starting with a scheme (such as `https:` or `mailto:`) or `//` is external: count it, do not check it. A link containing `\` is `bad separator`.
- Drop any `?` part and decode `%20`. `/x` starts at `SITE`; other paths start at the source file's folder; `#x` means this file. A folder means its `index.html`.
- A path that climbs above `SITE` is `outside site`. A file that does not exist with exactly that letter case is `missing file`, even on Windows or macOS.
- After `#`, the target must be an HTML file with that exact `id`, or it is `missing fragment`.
- Print `SOURCE -> LINK (REASON)` for each broken link, by source path in character-code order, then page order. Show paths with `/` and links as written. End with `P pages, O ok, B broken, E external`.
- `--orphans` then prints `orphan: PATH` for each page you cannot reach from `index.html` by following good links.
- Exit with 0 if nothing is broken, 1 if something is, and 2 if `SITE` is not a folder. Orphans alone do not fail.

## Sample site

Create `site/` with these files. `img/logo 1.png` may hold any bytes.

```html
<!-- index.html -->
<h1 id="intro">Home</h1>
<a href="docs/start.html#top">a</a> <a href="docs/">b</a>
<a href="About.html">c</a> <a href="https://example.test/">d</a>
<a href="#intro">e</a> <!-- <a href="old.html">old</a> -->
<img src="img/logo%201.png">

<!-- about.html -->
<a href="/index.html">a</a> <a href="index.html#Intro">b</a>
<a href="mailto:team@example.test">c</a> <a href="docs\start.html">d</a>

<!-- docs/start.html -->
<h1 id="top">Start</h1>
<a href="../missing.html">a</a> <a href="../index.html#intro">b</a>
<a href="../index.html#intro">c</a> <a href="../../secret.html">d</a>
<a href="index.html?lang=en">e</a> <a href="../img/logo%201.png#big">f</a>

<!-- docs/index.html -->
<a href="//cdn.example.test/a">a</a> <a href="start.html">b</a>

<!-- draft.html -->
<a href="index.html">a</a>
```

A comment such as `<!-- about.html -->` only names the file that follows.

## Build and check

1. Extract the links. There are 19 in 5 pages, 3 of them external, and none is `old.html`.
2. Check files, ignoring `#` parts. Four links are broken: `docs\start.html`, `../missing.html`, `../../secret.html` and `About.html`.
3. Add fragment checks. Expect exit code 1 and:

   ```text
   about.html -> index.html#Intro (missing fragment)
   about.html -> docs\start.html (bad separator)
   docs/start.html -> ../missing.html (missing file)
   docs/start.html -> ../../secret.html (outside site)
   docs/start.html -> ../img/logo%201.png#big (missing fragment)
   index.html -> About.html (missing file)
   5 pages, 10 ok, 6 broken, 3 external
   ```

4. `--orphans` adds `about.html` and `draft.html`. Change `About.html` in the index to `about.html`: 11 ok, 5 broken, and only `draft.html` is an orphan. Add an empty `missing.html`: 6 pages, 12 ok, 4 broken. A folder with one empty page exits with 0.

## Hints

- Turn each link into a target path and a fragment before checking.
- List the real files once, then compare names exactly.

## Extra challenge

Add `--json` to print the same results as structured data.
