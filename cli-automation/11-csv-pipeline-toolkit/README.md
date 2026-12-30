# 11. CSV Pipeline Toolkit

Build small commands that filter, sort and cut down CSV files (tables saved as comma-separated text), and that can be chained together. It helps people answer questions about a spreadsheet export without opening it.

**Time:** about 6–9 hours

Before you start, you should know how to use a CSV library, read standard input (text another program sends in), and use a pipe (`|`), which feeds one command's output to the next.

## What to build

- `csvt filter COL OP VALUE`, `csvt select COL,COL`, `csvt sort COL [--num] [--desc]` and `csvt head N`. Each reads the file named last, or standard input if none is given. The first line is the header and is always written.
- `OP` is `eq` or `ne` (exact text), or `gt` or `lt` (whole numbers, such as `-5`; `VALUE` must be one). For `gt` and `lt`, a blank or non-number cell never matches; write `skipped K rows: not a number in COL` to standard error.
- `sort` is by character code, or by value with `--num`. Equal rows keep their input order. With `--num`, blank and non-number cells go last in both directions, in input order.
- `head N` keeps the first `N` data rows; `N` is 0 or more.
- Accept LF or CRLF line endings and a UTF-8 byte order mark (a hidden mark at the start). Always write LF. Quote a field only if it holds a comma or a quote, doubling inner quotes. Core fields have no line breaks.
- Only CSV goes to standard output; messages go to standard error. Exit with 0 on success, even with no rows; 2 for bad usage or `unknown column: NAME`; 3 for an unreadable or empty input, or `line N: expected 4 fields, got 3` (with the real numbers). On 2 or 3, write no CSV.

## Sample file

Save as `people.csv`.

```text
id,name,team,score
1,"Lee, Sam",art,82
2,Mira,lab,91
3,Jo,art,
4,Ana,ops,75
5,"Ray ""Ace"" Diaz",lab,91
6,Ben,art,82
7,Kai,ops,n/a
8,Noor,art,68
9,"Park, Eun",lab,75
10,Uma,ops,100
11,Tao,art,9
12,Ivy,lab,-5
```

## Build and check

1. `csvt filter team eq art people.csv` prints the header and the rows with IDs 1, 3, 6, 8, 11, unchanged. Using `music` prints only the header, with exit code 0.
2. Run `csvt sort score --num --desc people.csv | csvt head 4 | csvt select "name,score"` (PowerShell splits an unquoted comma list):

   ```text
   name,score
   Uma,100
   Mira,91
   "Ray ""Ace"" Diaz",91
   "Lee, Sam",82
   ```

   Without `--num` and `--desc`, `sort score` starts with IDs 3, 12, 10.

3. `filter score gt 82` gives IDs 2, 5, 10. `filter score lt 75` gives 8, 11, 12. Both report 2 skipped rows, and piping into `csvt select id` still works.
4. `select "name,state"` exits with 2 and prints no CSV. A file holding the header and `13,Zed,art` exits with 3, naming line 2. A CRLF copy of `people.csv` gives the same output bytes as the original.

To see an exit code, run one command, then `echo $?`, or `$LASTEXITCODE` in PowerShell. Windows PowerShell 5.1 rewrites piped text, so compare bytes in PowerShell 7.4 or later, Command Prompt or a Unix shell.

## Hints

- Share one reader and one writer between all four commands.
- Finish checking the input before writing the first line.

## Extra challenge

Support quoted fields that contain line breaks, and report line numbers correctly after them.
