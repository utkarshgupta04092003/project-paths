# 33. Spreadsheet Formula Playground

Build a small spreadsheet that helps a learner see how one change flows through formulas, and why some formulas can never finish.

**Time:** about 14–18 hours

Before you start, you should know how to build a grid on a page, split a short piece of text into parts, and save data in the browser.

## What to build

- Show columns A–E and rows 1–5. A cell holds nothing, a number, text, or a formula starting with `=`.
- Formulas use positive numbers, cell names (in either letter case) and `+ - * /`, without brackets. Do `*` and `/` before `+` and `-`.
- Show results with up to 6 decimal places and no trailing zeros. A referenced empty cell counts as 0.
- Show `#DIV/0!` for division by zero, `#VALUE!` for using text in a sum, and `#ERROR!` for a badly written formula or a cell outside the grid. Formulas reading an error show the same error.
- A circular formula depends on its own result. Show `#CIRC!` in the loop and in cells that depend on it. List the loop, such as `B1 → C1 → B1`.
- Arrow keys move between cells. Enter starts and saves an edit. Escape cancels it. Show the selected cell's typed content above the grid.
- Save typed content across reloads. “Reset” restores the sample. At 360 pixels wide, only the grid may scroll sideways.

## Sample cells

| Cell | Typed content |
| :--- | ---: |
| A1 | `5` |
| A2 | `7` |
| B1 | `=A1+A2` |
| C1 | `=B1*2` |
| D1 | `=C1-A1` |

## Build and check

1. Calculate the sample. B1, C1, D1 should show 12, 24, 19. Change A1 to `8`. They should show 15, 30, 22.
2. Enter these and check each result:

| Cell and content | Result |
| :--- | ---: |
| E1: `=a1+a2*2` | 22 |
| E2: `=A1/3` | 2.666667 |
| A3: `=A1/0` | `#DIV/0!` |
| A4: `=A3+1` | `#DIV/0!` |
| A5: `hello` | hello |
| B5: `=A5+1` | `#VALUE!` |
| B2: `=Z99` | `#ERROR!` |
| B3: `=A1+` | `#ERROR!` |
| C5: `=E5+1` | 1 |

3. Change B1 to `=A1+C1`. B1, C1 and D1 should show `#CIRC!`, with the loop listed. E1 stays 22. Restore `=A1+A2` and check for 15, 30, 22 and no loop message. Enter `=E3+1` in E3. It should report `E3 → E3`.
4. Using only the keyboard, edit A2 to `10`, then start another edit and cancel it. B1, C1, D1 should show 18, 36, 28. Reload and check again. Check the grid at 360 pixels wide, then reset and check for 12, 24, 19.

## Hints

- For each cell, record which cells its formula reads.
- While following those links, note which cells you are still in the middle of calculating.
- Recalculating everything is fine for a grid this small.

## Extra challenge

Add a `SUM` function for a range of cells, such as `=SUM(A1:A5)`.
