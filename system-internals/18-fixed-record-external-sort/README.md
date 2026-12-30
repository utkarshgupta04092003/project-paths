# 18. Fixed-Record External Sort

Sort more records than you choose to hold in memory.

**Time:** about 15–22 hours

Before you start, you should know file streams and priority queues.

## What to build

- Read at most two unsorted records into memory per run.
- Preserve input order on equal keys.
- Merge sorted runs through one lookahead per run.
- Close and remove temporary runs after a successful merge.

## Sample fixture

Input (key,id) in order (4,A),(1,B),(3,C),(1,D),(2,E). Run size two.

## Build and check

1. Write runs [(1,B),(4,A)], [(1,D),(3,C)], [(2,E)].
2. Merge output order B,D,E,C,A and verify both key-1 rows keep their input order.
3. Run on empty input and produce empty output with no run files.
4. Inject a bad row before publishing the output and confirm the previous final output stays readable.

## Hints

- Carry an input ordinal to break ties across runs.

## Extra challenge

Limit the number of simultaneously open runs by adding merge passes.
