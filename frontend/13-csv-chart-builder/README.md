# 13. CSV Chart Builder

Build a tool that helps a volunteer turn a small spreadsheet export into a bar chart and spot values that cannot be plotted.

**Time:** about 10–14 hours

Before you start, you should know how to read a text file, split data into rows and columns, and draw simple shapes from numbers.

## What to build

- Load a local CSV file (a text table with commas between values). The first line holds headings. Quoted values may contain commas. Trim outer spaces and ignore empty lines.
- Preview up to 10 rows. Let users choose a label column and a value column, starting with the first and second.
- Draw bars in file order, each with its label and value. Negative bars go below a zero line. Zero has no height but keeps its label. Repeated labels get separate bars.
- Plot only plain numbers, such as `8`, `-3`, or `12.5`. List each skipped value with its file line number. If none are numbers, show “Nothing to plot”.
- Reject a file with no data rows, or with a row that has the wrong number of values. Explain why and keep the previous chart.
- Save the loaded data and column choices across reloads. A Clear button removes them and shows “Choose a file”.
- Controls must work with a keyboard. At 360 pixels wide, only the preview and chart may scroll sideways.

## Sample files

`visits.csv`:

    Month,Visits,Change
    January,10,4
    February,20,0
    March,15,-3

`plants.csv`:

    Plant,Height cm,Note
    "Basil, sweet",12.5,new
    Mint,30,
    Fern,unknown,shade
    Fern,8,moved

`broken.csv`:

    Month,Visits
    April,12
    May

`empty.csv`:

    Month,Visits

## Build and check

1. Load `visits.csv`. Expect bars of 10, 20, and 15, with January half as tall as February. Choose Change. Expect 4, 0, and −3, with March below zero.
2. Load `plants.csv`. The preview should keep `Basil, sweet` as one value. Expect bars for Basil, sweet (12.5), Mint (30), and Fern (8), and a message that line 4 has `unknown`. Choose Note for values and check for “Nothing to plot”. Choose Height cm again.
3. Load `broken.csv`. The error should name line 3. Load `empty.csv` and check for “No data rows”. The plant chart should remain both times.
4. Using only the keyboard, choose Note as the label column, then reload. Expect the plant data with Note labels and Height cm values. Check the page at 360 pixels wide. Press Clear and reload. It should still ask for a file.

## Hints

- Turn the file into rows first, then check them, then draw.
- Splitting every line at every comma will break quoted text.
- Find the largest and smallest values before sizing bars.

## Extra challenge

Let users switch between bar order by file and by value.
