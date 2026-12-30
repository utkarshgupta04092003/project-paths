# 12. Regression Snapshot Tests

Protect a shop's stock report with snapshot tests: compare new output with a saved copy that a person has approved. This catches a regression (something that used to work and now does not) before the shop reads a wrong report.

**Time:** about 8–11 hours

Before you start, you should know how to read and write text files, sort records and write tests.

## What to build

- A report function. Prices are whole cents. The first line is `Stock report ` and a date that the test passes in.
- One line per product with a count above 0, such as `Yew x1 @ 25.05 = 25.05`. Order by value (count × price), largest first, then name A to Z. Money always has two decimals.
- Then `Sold out: ` with names A to Z, or `none`; then `Units: ` (sum of counts) and `Value: `. Every line, also the last, ends with a newline.
- A snapshot checker with named cases. It treats Windows and Unix line endings as equal, and nothing else.
- On failure, compare line by line at the same position and show each differing line number with expected and actual text. Report a missing final newline separately.
- A missing snapshot is a failure. Only an explicit update command, naming one case, may write a snapshot.

## Sample data

Date `2030-01-05`. Each entry is name, count, price, in input order.

```text
normal: Oak 2 1250, Elm 4 500, Fir 0 900, Ash 5 400,
        Yew 1 2505, Bay 10 99, Cedar 0 1500, Pine 3 5
ties:   Plum 1 600, Kiwi 2 300, Fig 3 200
empty:  no products
```

## A teammate's "cleaned up" version

Sorting keeps input order when keys are equal. `//` divides and rounds down; `mod` is the remainder.

```text
money(c): return text(c // 100) + "." + text(c mod 100)
report(rows, date):
    lines = ["Stock report " + date]
    kept = rows with count > 0
    sort kept by count * price, largest first
    for r in kept:
        add r.name + " x" + r.count + " @ " + money(r.price)
            + " = " + money(r.count * r.price) to lines
    out = names of rows with count == 0
    if out is not empty: add "Sold out: " + join(out, ", ") to lines
    add "Units: " + length(kept) to lines
    add "Value: " + money(sum of count * price) to lines
    return join(lines, newline)
```

## Build and check

1. Write your report. The `normal` case has 10 lines: the date line; Yew, Oak, Ash, Elm, Bay, Pine; `Sold out: Cedar, Fir`; `Units: 25`; `Value: 100.10`.
2. Read all three outputs by hand, then save them with the update command. All three pass. A copy with Windows line endings passes; one extra space fails.
3. Check the teammate's version. All three fail and each lacks a final newline. Differing lines: `normal` 2, 3, 4, 5, 7, 8, 9; `ties` 2 to 7; `empty` 2 to 4. No snapshot file changes.
4. The shop asks for a new line, `Products: ` and the number of product lines, just above `Units`. Update only `normal`: it passes, the other two fail. Review and update them too.

## Hints

- Read a new snapshot before you trust it. A saved bug looks like a passing test.
- Pass the date in, so tomorrow's run gives the same text.

## Extra challenge

List snapshot files that no test uses, and fail the run until they are removed.

## Check your findings

| In the teammate's output | Right | Wrong |
| :--- | ---: | ---: |
| Yew's price | 25.05 | 25.5 |
| `ties` product order | Fig, Kiwi, Plum | Plum, Kiwi, Fig |
| Sold out names | Cedar, Fir | Fir, Cedar |
| `empty`, sold out line | `none` | line missing |
| `normal` units | 25 | 6 |
| End of file | newline | no newline |
