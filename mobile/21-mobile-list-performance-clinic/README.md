# 21. Mobile List Performance Clinic

Build a slow 2,000-item list, then fix it and measure the difference. It helps a developer whose app stutters and who needs evidence, not guesses.

**Time:** about 13–18 hours

Before you start, you should know how to show lists and have run your toolkit's profiler (a tool that measures speed).

## What to build

- Generate IDs 1–2000: title `Item ID`; category by ID ÷ 3 remainder (0 Fruit, 1 Tool, 2 Book); price = (ID × 37) mod 100, where mod means remainder.
- A slow screen builds every row at once. A fast screen **virtualizes**: it builds only rows near the view.
- In a test model, rows are 80 units high and the view 800. **Visible** rows have some part inside the view; meeting only at an edge does not count. **Active** rows add 5 before and 5 after, within the list. The scroll offset is how far you have scrolled.
- Filter by category, and sort by Feed order (the starting order) or price then ID. Either change returns to offset 0.
- Selection follows the ID, not the row position. Show how many are selected, and how many of those pass the filter.
- **Add five** puts IDs 2001–2005 at the top, using the same rules. **Delete selected** removes them. In both, the first visible item, if kept, stays at the same spot on screen.
- A test screen sets the offset and shows visible and active IDs. The model is your own code, so results do not depend on your toolkit.

## Sample rows

Use these to check your generator.

| Title | Category | Price |
| :--- | ---: | ---: |
| Item 1 | Tool | 37 |
| Item 2 | Book | 74 |
| Item 3 | Fruit | 11 |
| Item 73 | Tool | 1 |
| Item 100 | Tool | 0 |
| Item 2000 | Book | 0 |

## Build and check

1. The slow screen reports 2,000 rows built. At offset 0 the model shows 1–10 visible, 1–15 active. At 4000: visible 51–60, active 46–65. At 4040: visible 51–61, active 46–66.
2. At 159200: visible 1991–2000, active 1986–2000. Select 55, 56 and 57, scroll away and back: all stay selected.
3. Filter Book: 667 items, visible 2, 5, … 29, active up to 44, and "3 selected, 1 in filter". Show All and sort by price: visible 100, 200, … 1000. At offset 1600: 73, 173, … 973. Still 3 selected.
4. Return to Feed order. Select 10, then set offset 4040. Add five: offset becomes 4440 and ID 51 stays in place. Delete selected: 2,001 items, offset 4360, visible 51–54 and 58–64, active 46–54 and 58–69.

Then use your toolkit's ready-made virtualized list on the real screen. Record the same scroll three times on both screens, in the build closest to what users run that your emulator or simulator allows. Some toolkits allow only debug builds there; if so, use that for both screens and say so. Report frame times (time to draw each picture) and rows built. There is no target number: emulator timings differ from a phone's. A real-device run is optional.

## Hints

- Work out first and last visible positions with division, then widen.
- A toolkit may keep more rows than your model. Report what you measure.

## Extra challenge

Give rows two heights and keep positions correct.
