# 31. Large Photo Library

Build a photo library that helps a club archivist find one picture among hundreds, even while the library is still loading.

**Time:** about 14–18 hours

Before you start, you should know how to show a list from data, filter it as someone types, and run work in small pieces with a timer so the page can still react.

## What to build

- Index (add to the searchable list) 500 photo records in batches of 50. Show “Indexed N of 500”. A saved “slow indexing” switch waits 1 second before each batch.
- Show indexed photos in ID order as cards with a thumbnail (small preview), name and date.
- Load a thumbnail only when its card is on screen or within one screen height of it. Show a placeholder until then, and a count of thumbnails requested.
- Search names and dates for the typed text. Ignore letter case and spaces at either end. An empty box shows every indexed photo. Save the search text across reloads.
- With no matches, show “No matches yet” during indexing and “No photos match” afterwards. Add new matches as batches arrive.
- If a picture fails to load, show “Could not load” and its file name on that card. Other cards keep working.
- Support keyboard use. At 360 pixels wide, cards must wrap without sideways scrolling.

## Sample photos

In any drawing program, make five 1200 by 800 pixel JPEG pictures. Use a different colour for each and write its topic on it: beach, forest, market, snow, garden.

Generate records with IDs 1 to 500. Topics repeat in that order: ID 1 is beach, ID 5 is garden, ID 6 is beach. The name is the topic and the three-digit ID, such as `beach-001.jpg`. Every record uses its topic's picture.

IDs 1–5 are dated `2026-01-01`, IDs 6–10 are `2026-01-02`, and so on, five per day. ID 500 is `2026-04-10`.

One exception: ID 8, `market-008.jpg`, uses `broken.jpg`. Make it by saving the words `not a picture` as text and renaming the file.

## Build and check

1. Show the cards. In a window about 1200 by 800 pixels, with cards at least 150 pixels wide and high, fewer than 100 thumbnails should be requested before you scroll. Scroll to the end. The last card should be `garden-500.jpg`, dated `2026-04-10`.
2. Add search. `BEACH` should give 100 cards, `beach-0` 20, `2026-01-01` 5, and `2026-04` 50. `zebra` should show “No photos match”.
3. Turn on slow indexing, clear the box and reload. At once, type `garden-500`. The box should accept each letter without delay and show “No matches yet”. After about 10 seconds, one card should appear.
4. Turn slow indexing off and search `market-00`. Expect `market-003.jpg` and `market-008.jpg`. The second should report that it could not load, while the first shows its picture. Reload and check that the search remains. Using only the keyboard, clear it. Check the page at 360 pixels wide.

## Hints
- Browsers can tell you when an element comes near the screen.
- Pause between batches so typing gets a turn.

## Extra challenge

Let users add saved tags to photos and search those too.
