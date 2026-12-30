# 14. Find the Breaking Commit

Find a regression in a disposable nine-commit history.

**Time:** about 8–12 hours

Before you start, you should know basic Git and assertions.

## What to build

- Create linear revisions C1 through C9 in a throwaway repo.
- Use an executable check with clear good/bad statuses.
- Record attempted candidates.
- Confirm the breaking commit's parent directly.

## Sample fixture

A fee function should return 2 for a fixture order. C1–C5 return 2; C6–C9 return 3. Each commit changes a numbered fixture file so it exists even if behavior is unchanged.

## Build and check

1. Confirm C1 is good and C9 bad.
2. Run bisection and report C6 as the first bad revision.
3. Test C5 and C6 directly and record good then bad.
4. Finish and verify the scratch repo returns to its original branch.

## Hints

- Ensure the test can run on every candidate without branch-specific setup.

## Extra challenge

Repeat with one unbuildable revision and report how the evidence narrows the range.
