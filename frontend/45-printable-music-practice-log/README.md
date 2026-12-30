# 45. Printable Music Practice Log

Build a practice log that helps a music student record sessions and print a tidy weekly summary for a teacher.

**Time:** about 14–18 hours

Before you start, you should know how to build forms, group records by date, save them in the browser, and style a page differently for printing.

## What to build

- Let users add, edit, and delete sessions with a date, piece name, whole minutes from 1 to 600, and an optional note up to 500 characters. Reject other values and keep old data.
- Choose any date to show its Monday-to-Sunday week. List sessions by date, then in the order added.
- Show daily totals, piece totals, and a week total in minutes. Trim spaces and ignore letter case when matching piece names. Show the first spelling among that week's sessions. List pieces by most minutes, then name A–Z.
- Printing shows only the chosen week: its dates, sessions, notes, and totals, without buttons or forms, in text of at least 12 point. Across pages, repeat column headings and keep each session on one page.
- An empty week shows “No practice recorded”, its dates, and a total of 0.
- Save across reloads. Support keyboard use. At 360 pixels wide, long notes wrap without sideways scrolling.

## Sample sessions

| Piece | Date | Minutes | Note |
| :--- | ---: | ---: | ---: |
| Scales in G | 2026-03-02 | 20 | Keep notes even |
| River Waltz | 2026-03-04 | 30 | Bars 1 to 16 |
| scales in g | 2026-03-08 | 10 | Left hand only |

For long pages, add a “Load long week” test button. It adds sessions numbered 1 to 60, named `Exercise 01` to `Exercise 60`, each 5 minutes. Their dates cycle Monday 23 March to Sunday 29 March, then start again. Each note is `Play slowly, then repeat.` Pressing the button again adds nothing.

## Build and check

1. Using only the keyboard, add the three sessions. Week 2–8 March should total 60, with daily totals 20 on Monday, 30 on Wednesday, and 10 on Sunday. Piece totals are River Waltz 30, then Scales in G 30.
2. Add River Waltz, 15 minutes, on 9 March. Print preview for week 2–8 March must still total 60. Week 9–15 has one session and 15 minutes. Week 16–22 shows the empty message.
3. Try minutes 0, 601, 2.5, and a blank piece; all are rejected. In the first week, change Sunday to 5: total 55, River Waltz 30, Scales in G 25. Delete Wednesday and reload. The total should be 25.
4. Load the long week. Expect 300 minutes: 45 each Monday to Thursday, and 40 each Friday to Sunday. Preview on A4 portrait. It should use at least two pages, with repeated headings and no split session. Check the screen at 360 pixels wide.

## Hints

- Build the screen and printed views from the same records.
- Treat a date as a calendar day. Converting it to a moment in time can shift it.
- Print preview lets you test without using paper.

## Extra challenge

Add a monthly summary page with minutes for each week. Count each session in its own month only.
