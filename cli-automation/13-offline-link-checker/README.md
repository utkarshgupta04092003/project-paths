# 13. Offline Link Checker

Check a small published website folder from the terminal.

**Time:** about 7–10 hours

Before you start, you should know relative paths and HTML parsing.

## What to build

- Resolve local links against the source page.
- Verify target HTML fragments.
- Ignore external URLs and count them separately.
- Report a stable list in source path order.

## Sample fixture

Files: index.html links docs/start.html#top and https://example.test; docs/start.html defines top and links ../missing.html and ../index.html#intro; index.html defines intro.

## Build and check

1. Check both valid fragment links and count two successes.
2. Report exactly one missing target from docs/start.html and one skipped external URL.
3. Add missing.html; expect three successes and zero failures.
4. Remove intro from index.html; expect one missing fragment and two successes.

## Hints

- Split fragment handling from file path resolution.

## Extra challenge

Support a configurable default index document for folder links.
