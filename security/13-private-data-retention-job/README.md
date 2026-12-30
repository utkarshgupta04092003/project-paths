# 13. Private Data Retention Job

Clean expired fictional support records under an explicit retention policy.

**Time:** about 8–11 hours

Before you start, you should know date arithmetic and small data stores.

## What to build

- Delete case content aged at least 30 UTC days after closure.
- Preserve open cases and cases on hold.
- Keep only deletion counts and run IDs in the job log.
- Make repeated runs safe.

## Sample fixture

Set today to April 1, 2026. A closed March 1, B closed March 3, C closed March 2 on hold, D open, E closed March 2 with no hold.

## Build and check

1. Run a dry run: A and E qualify, and zero records change.
2. Apply and count two deletions, leaving B,C,D.
3. Repeat at the same date and count zero deletions.
4. Remove C's hold and rerun: count one, leaving B,D. Confirm no case content in the job log.

## Hints

- Perform the age and hold checks together before committing deletions.

## Extra challenge

Add a retention duration for different record classes.
