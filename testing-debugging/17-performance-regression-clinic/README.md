# 17. Performance Regression Clinic

Find unnecessary work in a report that matches records by ID.

**Time:** about 11–16 hours

Before you start, you should know maps and simple profilers.

## What to build

- Create an eager baseline that visits every pair.
- Add an indexed version.
- Preserve results and stable ordering.
- Use exact operation counts before comparing noisy durations.

## Sample fixture

Left IDs 1,2,3,4 and right IDs 2,4,6. Baseline checks all pairs. Indexed version builds one map entry per right row then looks up every left row.

## Build and check

1. Verify the baseline reports matches 2 and 4 after 12 comparisons.
2. Measure the index build at three inserts and four lookups with the same matches.
3. Generate left 1–100 and right even IDs 2–100: baseline 5000 comparisons versus 50 inserts and 100 lookups.
4. Profile multiple runs and report the median alongside input size and exact operation counts.

## Hints

- Time both implementations after matching their observable outputs.

## Extra challenge

Handle duplicate right-side IDs by storing a list for each ID.
