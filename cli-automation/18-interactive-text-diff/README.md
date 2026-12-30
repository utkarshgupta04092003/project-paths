# 18. Interactive Text Diff

Compare lines from two short files and show edits in a terminal.

**Time:** about 11–16 hours

Before you start, you should know lists and input streams.

## What to build

- Compute a shortest insertion/deletion script.
- Prefer deleting first during tied choices.
- Show unchanged context.
- Use status 0 for identical inputs, 1 for differences and 2 for input errors.

## Sample fixture

Old lines: oak, ash, birch. New lines: oak, elm, birch, cedar. Use one line of context and UTF-8 files.

## Build and check

1. Compare identical copies and get status 0 with no hunk.
2. Compare fixture versions and report removal ash, additions elm and cedar, and status 1.
3. With one context line, verify oak and birch each display once in the hunk.
4. Point to a missing input and verify status 2 and no partial diff.

## Hints

- Separate alignment from formatting so a hunk can be tested on its own.

## Extra challenge

Add a whitespace-normalized comparison option without altering displayed text.
