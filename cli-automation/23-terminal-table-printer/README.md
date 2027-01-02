# 23. Terminal Table Printer

Build a tool that prints data as a neat table, even with Japanese text, accents and narrow windows. It helps people read exported lists in a terminal.

**Time:** about 6–9 hours

Before you start, you should know that Unicode gives every character a number (such as U+0301), and that display width (columns used on screen) differs from length in bytes or characters.

## What to build

- `table FILE --width N --out OUT` reads UTF-8 lines of cells split by `;`. The first line is the header. Missing cells are blank. Extra cells are `line N: too many cells`.
- Use this width rule for each character. Width 0: U+0300–U+036F and U+200B. Width 2: U+1100–U+115F, U+2E80–U+A4CF, U+AC00–U+D7A3, U+F900–U+FAFF, U+FF00–U+FF60 and U+1F300–U+1F9FF. Everything else: 1.
- A column starts as wide as its widest cell, at least 2. A row is `| a | b |`: one space each side of every padded cell. Under the header, print `|`, then width+2 dashes and `|` for each column.
- If a row is wider than `N`, shrink the widest column by 1 and repeat. On a tie, shrink the leftmost. Never go below 2; if it still does not fit, print `width too small`.
- Wrap cells at spaces, fitting as many words per line as possible. Cut a word wider than its column into the longest pieces that fit. Never split a character, or a mark of width 0 from the letter before it.
- A column is numeric if every non-blank data cell looks like `-2` or `4.5`. Right-align it and its header; left-align others.
- Exit with 0 on success, 2 for bad usage or input, and 3 for `width too small`.

## Sample file

Save as `stock.txt`. Type `<e>` as the letter `e` followed by U+0301 (an accent that sits on the letter before it). Other accented letters are single characters.

```text
name;qty;note
A;5;ok
猫;12;黒い 猫
<e>;3;café
Ali Khan;-2;needs two new chairs
Zoë;;
ねこねこ;100;hi
ＡＢ;7;wide
Bo;0;supercalifragilistic
Mia;4.5
Lu;12;ok
```

## Build and check

1. `--width 80` gives column widths 8, 3 and 20, and 12 lines, each 41 columns wide. It starts:

   ```text
   | name     | qty | note                 |
   |----------|-----|----------------------|
   | A        |   5 | ok                   |
   ```

2. `--width 32` gives widths 8, 3, 11 and 14 lines. The long word becomes `supercalifr` and `agilistic`.
3. `--width 24` gives widths 5, 3, 6 and 20 lines. `ねこねこ` becomes `ねこ` twice, `黒い 猫` takes two lines, and the Ali row is:

   ```text
   | Ali   |  -2 | needs  |
   | Khan  |     | two    |
   |       |     | new    |
   |       |     | chairs |
   ```

4. `--width 16` works, with every line 16 columns. `--width 15` exits with 3 and creates no output file. Change `100` to `1,000`: the `qty` column is now left-aligned.

## Hints

- Write `width(text)` first, and use it instead of your language's length everywhere.
- Write to a file, because some terminals draw wide characters unevenly. Check widths with your function.

## Extra challenge

Handle emoji joined into one picture by U+200D (an invisible joining character).
