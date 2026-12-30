# 15. Website Session Builder

Turn an offline click log into visits.

**Time:** about 9–13 hours

Before you start, you should know window functions and timestamp arithmetic.

## What to build

- Sort each visitor by minute and event ID.
- Begin a new session only when the gap exceeds 30 minutes.
- Remove repeat event IDs.
- Report first event, duration and event count.

## Sample fixture

Events (id, visitor, minute): (e4,A,61),(e1,A,0),(e2,A,30),(e3,A,30),(e4,A,61),(e5,B,5).

Download the starter data from [events.csv](events.csv).

## Build and check

1. Deduplicate to five unique events.
2. For A, report gaps 30,0,31 after the first event.
3. Report A session 1 with first e1, count 3, duration 30; session 2 starts e4 with count 1 and duration 0.
4. Report B with one session starting e5; changing threshold to 31 leaves A with one session.

## Hints

- Compute gaps before assigning a running session number.

## Extra challenge

Compare visit counts under multiple thresholds.
