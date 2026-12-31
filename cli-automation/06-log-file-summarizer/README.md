# 06. Log File Summarizer

Build a tool that turns a long log (a program's record of events) into a short report. It helps whoever runs a service see errors and slow parts quickly.

**Time:** about 11–16 hours

Before you start, you should know how to validate text fields, count with maps, sort numbers, and process a file line by line.

## What to build

- `logsum FILE [--from TIME] [--to TIME]` reads lines made of `TIME LEVEL SERVICE MS MESSAGE`, separated by single spaces. `TIME` looks like `2030-04-01T10:00:00Z`; `LEVEL` is `INFO`, `WARN` or `ERROR`; `SERVICE` is small letters; `MS` (milliseconds) is digits; the message is the non-empty rest.
- Ignore blank lines but count their line numbers. Other bad lines are invalid; list the first 10 numbers in brackets, or no brackets if none.
- `--from` is included and `--to` is excluded. They filter valid lines only.
- For each service, by name, report lines, errors, average and p95. Round the average to a whole number, halves up. For p95, sort the times and take position `ceil(0.95 × count)`, counting from 1 (`ceil` rounds up).
- Show up to 3 `ERROR` messages by count, then text. If none, print `Top errors: none`.
- Exit with 0 if clean, 1 if any line is invalid (the report still prints), and 2 for a missing file, a badly formed time, or `--from` not before `--to`.

## Sample log

Save as `app.log`, ending with a line break. Line 6 is blank.

```text
2030-04-01T10:00:00Z INFO auth 100 user signed in
2030-04-01T10:00:05Z INFO shop 40 cart viewed
2030-04-01T10:00:09Z ERROR shop 900 payment timeout
2030-04-01T10:01:00Z WARN auth 300 slow password check
2030-04-01T10:01:30Z ERROR auth 50 token expired

2030-04-01T10:02:00Z ERROR shop 1100 payment timeout
this line is broken
2030-04-01T10:02:10Z INFO shop 61 cart viewed
2030-04-01T10:03:00Z DEBUG auth 5 cache hit
2030-04-01T10:03:30Z ERROR shop fast payment timeout
2030-04-01T10:04:00Z INFO auth 150 user signed in
```

## Build and check

1. Run `logsum app.log`. Expect exit code 1 and:

   ```text
   Lines: 8 valid, 3 invalid (8, 10, 11)
   Levels: ERROR 3, WARN 1, INFO 4
   Service auth: 4 lines, 1 errors, avg 150 ms, p95 300 ms
   Service shop: 4 lines, 2 errors, avg 525 ms, p95 1100 ms
   Top errors:
   2 payment timeout
   1 token expired
   ```

2. Use `--from 2030-04-01T10:01:00Z --to 2030-04-01T10:02:10Z`. Expect 3 valid, the same invalid lines, `ERROR 2, WARN 1, INFO 0`; auth: 2 lines, 1 errors, avg 175, p95 300; shop: 1 lines, 1 errors, avg 1100, p95 1100. The top errors each count 1, payment first.
3. An empty file gives `Lines: 0 valid, 0 invalid`, zero levels, no service lines, `Top errors: none`, and exit code 0. A missing file exits with 2.
4. Repeat the sample 100,000 times into `big.log`. Expect 800,000 valid and 300,000 invalid. The listed numbers are 8, 10, 11, 20, 22, 23, 32, 34, 35, 44. Averages and p95 values match step 1; line and error counts are 100,000 times larger.

## Hints

- Parse each line into a record or a rejection before counting.
- You need the durations for p95, but not the whole lines.

## Extra challenge

Add `--json` to print the same report as structured data.
