# 06. Data Table Workbench

Build a book table that helps a librarian sort a long list and keep only the columns they need.

**Time:** about 8–12 hours

Before you start, you should know how to build a table from a list of records, sort that list, and save a small setting in the browser.

## What to build

- Show 2,000 books in ID order. With no books, show “No books”.
- Choose a heading to sort, and again to reverse. Sort numbers as numbers. Ignore letter case in text. Break ties by lowest ID, in both directions.
- Let users hide and show Author, Year, and Pages, and save that choice. If it cannot be read, show every column. Hiding the sorted column returns to ID order.
- Support keyboard use. After a sort, keep focus (where key presses go) on that heading. Show the direction with text or a symbol.
- Keep headings visible while scrolling. At 360 pixels wide, only the table may scroll sideways.

## Sample books

| Title | ID | Author | Year | Pages |
| :--- | ---: | ---: | ---: | ---: |
| River Notes | 1 | Asha Nair | 2019 | 220 |
| Atlas of Clouds | 2 | Ben Okafor | 2021 | 340 |
| River Notes | 3 | Carla Diaz | 2015 | 180 |
| Night Garden | 4 | Dev Mehta | 2021 | 410 |
| bicycle Repair | 5 | Elena Rossi | 2018 | 150 |
| Winter Maps | 6 | Farid Khan | 2012 | 275 |

Generate IDs 7 to 2000 in your program. Name them `Sample Book 0007` to `Sample Book 2000`. Give each the author `Sample Author`, year 2000, and 100 pages.

## Build and check

1. Show the table. Check for 2,000 rows, starting with ID 1 and ending with ID 2000. Try an empty list and check for “No books”.
2. Sort by Title. The first six IDs should be 2, 5, 4, 1, 3, 7, and the last should be 6. Reverse it. The first two should be 6, 2000, and the last five should be 1, 3, 4, 5, 2.
3. Sort by Year, newest first. The first six IDs should be 2, 4, 1, 5, 3, 6. Hide Year and check that IDs 1, 2, 3 are first. Also hide Author, reload, and check that both stay hidden. Damage the saved choice with the browser's developer tools and reload. All columns should return.
4. At 360 pixels wide, scroll to the bottom. The headings should stay visible and the last ID should be 2000. Using only the keyboard, sort by Title. The last ID should become 6, with focus still on Title.

## Hints

- Keep column choices apart from the book records.
- Sort a copy of the list. A tie needs a second comparison.
- Real buttons inside headings give you keyboard support.

## Extra challenge

Let users move columns left and right, and remember the order.
