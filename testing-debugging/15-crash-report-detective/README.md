# 15. Crash Report Detective

Diagnose a crash in a tiny fictional report pipeline.

**Time:** about 8–12 hours

Before you start, you should know errors and basic debugging.

## What to build

- Build stages parse, enrich and render.
- Missing destination should return a structured validation error.
- Capture sanitized traces for unexpected failures.
- Require a focused regression case before fixing.

## Sample fixture

Input A has destination West, B omits destination, C uses East. Buggy enrich attempts to uppercase the missing value. Test runner can select a single row.

## Build and check

1. Process A and C and report WEST and EAST.
2. Process B and observe an unexpected failure whose nearest app frame is enrich.
3. Replay just B to reproduce the issue, then validate earlier and confirm it becomes an expected missing_destination result.
4. Process A,B,C after the fix: two successful outputs and one validation error without a crash.

## Hints

- Distinguish the frame where data failed from the point where it first became invalid.

## Extra challenge

Add an unsupported destination case with a separate validation code.
