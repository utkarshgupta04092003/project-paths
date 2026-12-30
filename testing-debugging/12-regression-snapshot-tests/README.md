# 12. Regression Snapshot Tests

Protect a fictional report's serialized format with reviewed reference outputs.

**Time:** about 7–10 hours

Before you start, you should know text files and unit tests.

## What to build

- Fix clocks and input order.
- Normalize only line endings.
- Display a readable difference.
- Require explicit update mode to rewrite expected snapshots.

## Sample fixture

Inputs report title Stock and rows Oak=2,Ash=1. Expected canonical order Ash then Oak. Snapshot has lines Stock, Ash 1, Oak 2. Buggy fixture switches the two rows.

## Build and check

1. Check the correct fixture against the snapshot and pass.
2. Check the reordered fixture and show a failure with both row changes.
3. Run again and verify the snapshot file did not change.
4. Make an intentional format update to Stock count through update mode and rerun against the new snapshot.

## Hints

- Use fixed inputs rather than filtering arbitrary differences away.

## Extra challenge

Keep a manifest of which feature owns each snapshot.
