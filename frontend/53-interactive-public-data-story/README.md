# 53. Interactive Public Data Story

Build a short guided story that helps residents understand how three districts of a made-up town grew or shrank.

**Time:** about 18–26 hours

Before you start, you should know how to draw simple shapes and bar charts from data, keep several views in step with one value, and save that value in the browser.

## What to build

- Show a map, a bar chart for one year, and a data table with a sentence about the current step. All three read the same data.
- Previous and Next buttons move through four steps. Show “Step 1 of 4”. Disable Previous on the first step and Next on the last. Left and Right arrow keys do the same.
- Each step sets the year, the highlighted district and the sentence. Highlight it with an outline or label, not color alone.
- Choosing a district on the map, chart or table highlights it in all three without changing the step or sentence. Moving to another step restores that step's highlight.
- In 2025, show the highlighted district's change from 2015 in people and in percent, to one decimal.
- Use the same chart scale, 0 to 60,000, for both years.
- Show “No data” for a missing value, with no bar. A total that needs it says “Total unavailable”.
- Save the step across reloads. An invalid saved step opens step 1. At 360 pixels wide, nothing should scroll sideways.

## Sample data

Draw the map in a 300 by 200 box. Positions and sizes are across, then down.

| District | Top left | Size | 2015 | 2025 |
| :--- | ---: | ---: | ---: | ---: |
| Alder | 0, 0 | 150 × 200 | 50,000 | 56,000 |
| Birch | 150, 0 | 150 × 100 | 30,000 | 28,500 |
| Cedar | 150, 100 | 150 × 100 | 20,000 | 25,000 |

| Step | Year | Highlight | Sentence |
| :--- | ---: | ---: | :--- |
| 1 | 2015 | Alder | Alder held half the town's people. |
| 2 | 2025 | Birch | Birch lost residents. |
| 3 | 2025 | Cedar | Cedar grew fastest for its size. |
| 4 | 2025 | None | The town as a whole grew. |

With no district highlighted in 2025, show the town total and its change.

## Build and check

1. Show step 1. Expect Alder highlighted in all three views, with 50,000, and Cedar at 20,000. Alder's bar should be 2.5 times as tall as Cedar's.
2. Press Next: Birch, 28,500, −1,500 (−5.0%). Press Next: Cedar, 25,000, +5,000 (+25.0%). Choose Alder: expect 56,000, +6,000 (+12.0%), still on step 3.
3. Using only the keyboard, press Right. Step 4 should show no highlight, total 109,500, +9,500 (+9.5%). Press Left and check that Cedar is highlighted again.
4. Go to step 2 and reload. It should stay. Set the saved step to 9 and reload for step 1. Remove Birch's 2025 value from the data. Step 2 should say “No data”, and step 4 “Total unavailable”. Step 3 still shows Cedar's +25.0%. Check the page at 360 pixels wide.

## Hints

- Store each step as data, so one piece of code can draw any step.
- Keep “current step” and “current highlight” as separate values.
- Work out totals from the district values instead of typing them in.

## Extra challenge

Make a link open a specific step.
