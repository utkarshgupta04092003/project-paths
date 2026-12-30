# 43. Offline Recipe Binder

Build a recipe binder that lets a home cook download chosen recipes, search them without internet, and see which version they are reading.

**Time:** about 16–22 hours

Before you start, you should know how to load data from files with web requests, serve a folder on your own computer, and save data in the browser. You will learn to make a page open offline.

## What to build

- Read a catalogue file listing each recipe's ID, title, revision date, and file name. Each recipe file holds its title, revision date, and ingredients. No custom server code is needed.
- Let users download or remove each recipe. Mark it “Saved” with its saved revision, or “Not downloaded”. Pressing Download twice must not make two copies.
- After one online visit, the page must open offline, keeping the last catalogue seen. Opening an unsaved recipe offline explains why it is unavailable.
- Search saved recipes by part of a title or ingredient, ignoring letter case. List matches by title. A blank search lists all saved recipes. Show “No saved recipe matches” when none do.
- When online, reload the catalogue on each visit. If it has a later revision, show “Update available” and its date. Keep the old copy until the user chooses Update. A failed download or update keeps what was saved before.
- Support keyboard use and fit 360 pixels wide.

## Sample recipes

| Title | Revision | Ingredients |
| :--- | ---: | ---: |
| Flatbread | 2026-03-01 | flour, water, salt |
| Salad | 2026-03-01 | cucumber, tomato, lemon |
| Soup | 2026-03-01 | carrot, onion, vegetable stock |

The later Soup revision is 2026-04-15: carrot, onion, ginger, vegetable stock.

## Build and check

1. Download only Soup. Use developer tools to go offline, then reload. Search `CARR` and open Soup; it should show three ingredients and 2026-03-01. Search `tomato` and expect no saved match. Try opening Salad and check the explanation. Soup should still open.
2. Go online. Change Soup's recipe file and catalogue entry to the later revision, then reload. Expect “Update available: 2026-04-15”, while Soup still shows three ingredients.
3. Rename Soup's recipe file and press Update. Expect an error and the old copy. Restore the name and update. Go offline, reload, and search `ginger`. Soup should show four ingredients and 2026-04-15.
4. Go online, download Salad, go offline, and reload. A blank search lists Salad, then Soup. Remove Soup and search `onion`: no match. Reload and check that Soup is still “Not downloaded”. Repeat a search and open Salad by keyboard at 360 pixels wide.

## Hints

- The page's own files and the recipes the user chose are two separate things to keep.
- Save a recipe and its revision together. Replace the old copy only after the new one arrives whole.
- The browser's ordinary cache can hide a mistake. Make sure updates fetch fresh files.

## Extra challenge

Show each recipe's download size before downloading and the total space your saved recipes use.
