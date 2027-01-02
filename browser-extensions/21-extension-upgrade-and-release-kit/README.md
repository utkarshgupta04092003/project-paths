# 21. Extension Upgrade and Release Kit

Build a small word-list extension, upgrade its saved data safely and make release packages for Chromium and Firefox. It helps you ship updates without losing users' work.

**Time:** about 14–18 hours

Before you start, you should know extension manifests, storage, ZIP files and command-line scripts.

## What to build

- Old version: a popup lists words, and a test box replaces everything in `storage.local` with raw data. New version: "Watch this word" in the right-click menu adds a selected word.
- Schema (data layout number) 1 has no `schema` field. To make 2: keep text words, trim them, drop blanks and later repeats ignoring case. Each becomes `{"text":..., "on":true}`. Colours yellow, green and pink become `#ffff00`, `#90ee90`, `#ffc0cb`; others become `#ffff00`.
- Schema 3 is `{"schema":3,"lists":[...]}` with one list: `name` `Default`, plus the old `color` and `words`.
- Upgrade one step at a time on update or first read. Back up the original and replace data only after all steps succeed. Repeating changes nothing. Empty storage starts as schema 3 with no words and `#ffff00`. Otherwise, if `words` is not a list, or schema is newer than 3, change nothing and show an error.
- Permissions: `storage` for words and `contextMenus` for the menu.
- A release script validates 1 to 4 dot-separated numbers (0-65535, no extra leading zeros). The version must exceed the last release; missing parts count as 0. New permissions or host permissions need explicit approval.
- It makes two ZIPs with `manifest.json` at the root. Chromium uses `background.service_worker`; Firefox uses `background.scripts`, a `gecko.id` and `data_collection_permissions` requiring `none`. Include only listed files. Identical input gives identical bytes.

## Sample data and releases

A: schema 1.

```json
{"words":["Rain"," river ","rain","","  ","River","cloud",42,"Cloud","sun"],"color":"green"}
```

B: schema 2.

```json
{"schema":2,"words":[{"text":"fog","on":false},{"text":"dew","on":true}],"color":"#ffc0cb"}
```

Also try `{"words":[],"color":"blue"}`, `{"words":"rain"}` and `{"schema":9}`.

Last release: 1.9.0 with `storage`. Test candidates separately; only `contextMenus` is approved.

| Version | Added access | Result |
| :--- | ---: | ---: |
| 1.10.0 | contextMenus | pass |
| 1.9 | none | not higher |
| 1.8.5 | none | not higher |
| 1.10.0-beta | none | invalid |
| 1.010.0 | none | invalid |
| 1.11.0 | tabs | unapproved |
| 1.10.1 | localhost host | unapproved |

## Build and check

1. Load the old version, enter A, replace files in the same folder and reload. Default is `#90ee90` with Rain, river, cloud, sun, all on. Reload again: unchanged.
2. From the old version again: B keeps fog off and dew on. The empty list gets `#ffff00`. Bad and newer data stay unchanged.
3. On a page containing `<p>RAIN fog</p>`, after upgrading A, add `RAIN`: no change. Add `fog`: five words.
4. Every candidate gives its listed result. Build twice: matching files are byte-identical. No tests, notes or hidden files are inside. Load each package unzipped in its browser. Both manifests list exactly the two permissions.

## Hints

- Test each migration (data upgrade step) without a browser.
- ZIP entries store order and timestamps.

## Extra challenge

Add a restore button for the backup.
