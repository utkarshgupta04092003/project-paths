# 19. Home-Screen Progress Widget

Build a reading log with a home-screen widget (a small live panel outside the app). It helps a reader see today's goal without opening anything.

**Time:** about 14–20 hours

Before you start, you should know how to save records and follow your toolkit's widget guide. Cross-platform tools often need some native code here.

## What to build

- Add and delete books with a title, total pages and current page. Set a daily goal of 1–500 pages.
- Log a new page number: above the current one and at most the total. The difference counts for today. **Undo** reverses today's latest log. Deleting a book keeps pages already counted.
- The **current book** is the unfinished, existing book logged most recently.
- After each change, publish one **snapshot** (a complete copy of what the widget needs): format version 1, date, today's pages, goal, and the current book's ID, title, page and total, if any. Replace it in one operation.
- The widget shows `27 of 30`, a percentage rounded down and capped at 100, and `Title p. 115 of 120`, or **Pick a book**. With an earlier date than today, show 0 pages and keep the book.
- No snapshot: **Open the app to start**. A damaged one (unreadable, unknown version, missing field, negative number, goal 0, page above total): **Open the app to refresh**, with no numbers.
- Tapping opens the current book, or the book list if it no longer exists. A test screen previews any snapshot on any date, using the widget's own reading code.

## Sample books

Date 3 May 2027, goal 30.

| Title | Total pages | Current page |
| :--- | ---: | ---: |
| The Glass River | 300 | 40 |
| Maps of Salt | 120 | 100 |
| Night Gardeners | 210 | 0 |

## Build and check

1. With no data the preview says Open the app to start. Add books and goal: 0 of 30, Pick a book. Log Glass River to 52: 12 of 30, 40%. Pages 52 and 301 are then refused.
2. Log Maps to 115: 27, 90%. Log Maps to 120: 32, 100%, current book Glass River p. 52. Log Night Gardeners to 10: 42, that book. Undo: 32, Glass River. Undo: 27, 90%, Maps p. 115.
3. Preview on 4 May: 0 of 30, 0%, Maps p. 115. Set the app date to 4 May and log Maps to 117: 2 of 30, 6%.
4. Preview bad copies one at a time: pages −3, goal 0, page 121 of 120, version 99, no title, the text `hello`. Each asks to refresh. Delete Maps: 2 of 30, Glass River p. 52. Add the real widget to an emulator or simulator, and tap it to open Glass River.

## Hints

- Build and test the snapshot reader before the widget.
- Ask the system to refresh after publishing. It decides when, so do not promise an exact time or midnight.
- App and widget may not share storage by default. Read how your platform connects them.

## Extra challenge

Make a second, larger widget that lists all unfinished books.
