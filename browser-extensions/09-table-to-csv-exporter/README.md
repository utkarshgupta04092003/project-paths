# 09. Table to CSV Exporter

Build an extension that saves a web table as a CSV file (rows of comma-separated text). It helps people move a list into a spreadsheet without retyping.

**Time:** about 12–16 hours

Before you start, you should know DOM tables, two-dimensional arrays, CSV quoting and downloading a Blob (data held as a file).

## What to build

- The popup lists every table with its caption (or `Table N`, numbered in page order) and size as rows × columns. Empty tables cannot be exported.
- A `rowspan` or `colspan` cell fills its first position; covered positions are blank. An option repeats the value there instead. Short rows are padded.
- Skip hidden rows. Cell text is visible text: `<br>` becomes a line break, other runs of spaces and breaks become one space, and ends are trimmed. Exclude nested tables from the outer cell.
- Put `'` before a value starting `=`, `+`, `-` or `@`, unless it is a plain signed number such as `-3.5`. This stops spreadsheet formulas.
- Quote values containing a comma, quote or line break, doubling quotes. End every row, including the last, with CRLF. Use UTF-8 without a byte order mark.
- Name the file from the caption in lowercase, replacing runs other than `a–z` and `0–9` with `-` and trimming `-`. Otherwise use `table-N.csv`.
- Permissions: `activeTab` and `scripting`, to read the page only after a click. A download link needs none.

## Sample page

```html
<!doctype html><meta charset="utf-8">
<table>
<caption>Fee List (2027)</caption>
<tr><th>Name</th><th>Class</th><th>Fee</th><th>Note</th></tr>
<tr><td>Zoë Rao</td><td>5</td><td>1,200</td><td>Paid</td></tr>
<tr><td>Ben, Jr.</td><td rowspan="2">6</td><td>-300</td><td>Refund "late"</td></tr>
<tr><td>Chen Li</td><td>=SUM(C2:C3)</td><td></td></tr>
<tr><td>Dina</td><td colspan="2">Not enrolled</td><td>Line1<br>Line2</td></tr>
<tr hidden><td>Old</td><td>4</td><td>10</td><td>x</td></tr>
<tr><td>Eli</td><td>6</td><td>+5</td><td>@home</td></tr>
</table>
<table>
<tr><td>Outer A<table><tr><td>in1</td><td>in2</td></tr></table></td><td>  lots    of
 space </td></tr>
<tr><td>only one</td></tr>
</table>
<table><caption>Empty</caption></table>
```

## Build and check

1. The popup lists `Fee List (2027)` 6 × 4, `Table 2` 2 × 2, `Table 3` 1 × 2 and `Empty` 0 × 0.
2. Export Table 2 and Table 3. `table-2.csv` is `Outer A,lots of space` and `only one,` (34 bytes). `table-3.csv` is `in1,in2` (9 bytes).
3. Export the first table. `fee-list-2027.csv` contains:

```text
Name,Class,Fee,Note
Zoë Rao,5,"1,200",Paid
"Ben, Jr.",6,-300,"Refund ""late"""
Chen Li,,'=SUM(C2:C3),
Dina,Not enrolled,,"Line1
Line2"
Eli,6,+5,'@home
```

4. Turn on repeating. The Chen row starts `Chen Li,6,`, and Dina's is `Dina,Not enrolled,Not enrolled,` followed by the quoted note. The manifest lists only `activeTab` and `scripting`, with no content scripts or host permissions.

## Hints

- A later row's first cell may not belong in column 1.
- Keep page reading, grid building and CSV writing separate.
- If one browser's popup cannot download, use a normal extension page.

## Extra challenge

Preview the grid and let the user drop columns before export.
