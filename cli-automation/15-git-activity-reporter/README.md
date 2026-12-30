# 15. Git Activity Reporter

Summarize a throwaway Git history for a contributor report.

**Time:** about 8–12 hours

Before you start, you should know terminal Git basics.

## What to build

- Count non-merge commits in a half-open UTC date range.
- Group by a fixture alias map.
- List per-author dates and totals.
- Order by descending count then author name.

## Sample fixture

Fixture log: May 1 Ada change; May 2 a.dev change; May 2 Bo change; May 3 Ada merge; May 4 Bo change. Alias a.dev→Ada. Query May 1 up to May 4 UTC.

## Build and check

1. Select three non-merge commits in the range.
2. Report Ada=2, Bo=1 with Ada first.
3. Include merges: Ada becomes 3, Bo stays 1.
4. Move the exclusive end to May 5 and disable merges: both have 2, Ada sorts first.

## Hints

- Parse a stable machine format rather than human log output.

## Extra challenge

Report renamed files in a separate activity view.
