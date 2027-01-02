# 05. Page Comfort Reader

Build an extension that changes text size, spacing, width and colors, and remembers them for each site. It helps readers who find some pages tiring.

**Time:** about 8–12 hours

Before you start, you should know CSS specificity (which rule wins), forms, `storage` and extension messages.

## What to build

- A popup edits defaults and current-site settings. A site is scheme, host and port together.
- Settings: text size 80–200% in steps of 10; line spacing 1.2–2.0 in steps of 0.1; width 400–1200 pixels; theme `page`, `light`, `dark` or `sepia`. Reject other values and keep the old one.
- A site value wins over the default. A blank site value follows the default. A setting blank in both leaves the page alone.
- Size sets `p` and `li` to that percentage of 16 pixels. Spacing sets their `line-height`. Width sets `max-width` on `main`.
- Light is `#111111` text on `#ffffff`; dark `#e6e6e6` on `#121212`; sepia `#3b2f1e` on `#f4ecd8`. Color `body`, headings, `p` and `li`. Theme `page` changes no colors.
- Per-site `Off` removes all changes but keeps values. `Reset site` deletes them.
- Open tabs update without reloading.
- Ask only for `storage`. The content script matches `http://localhost/*`.

## Sample page

`read.html`, served on ports 8000 and 8001 (two sites):

```html
<!doctype html><meta charset="utf-8">
<style>
p { color: #999; font-size: 12px; }
main p.small { font-size: 14px !important; }
</style>
<main>
<h1>Tide tables</h1>
<p class="small">High water comes twice a day.</p>
<ul><li>Check the date.</li></ul>
<pre>06:10  3.2 m</pre>
</main>
```

## Build and check

Read values with `getComputedStyle` in the console. "The paragraph" means `p.small`.

1. Set default size 120 and theme sepia. On both ports the paragraph is `19.2px`, its color is `rgb(59, 47, 30)` and the body background is `rgb(244, 236, 216)`. The `pre` keeps its size.
2. On port 8000 set size 150 and spacing 1.5: paragraph `24px`, line height `36px`. Port 8001 stays `19.2px`. Set width 600: `main` has `max-width: 600px`. Size 210 or 155 is rejected.
3. Set default theme dark: both backgrounds are `rgb(18, 18, 18)`. Set port 8000 to light: it becomes `rgb(255, 255, 255)`, while 8001 stays dark.
4. Turn port 8000 off: paragraph `14px`, color `rgb(153, 153, 153)`, background `rgba(0, 0, 0, 0)`. Turn it on, reload the extension and page: `24px` returns. Reset site: port 8000 shows `19.2px` and the dark theme. Only `storage` is listed.

## Hints

- One style element is easy to replace and remove.
- `!important` alone does not beat a more specific `!important` rule.
- Both open tabs can hear when storage changes.

## Extra challenge

Add a reading ruler, a pale band that follows the keyboard from line to line.
