# 16. Static Site Assembly Tool

Turn a few plain content files and layouts into a small local site.

**Time:** about 10–14 hours

Before you start, you should know templates and directories.

## What to build

- Use one shared layout and per-page title fields.
- Regenerate pages whose own content or layout dependency changed.
- Remove output for removed sources.
- Show the changes in a dry run.

## Sample fixture

Pages Intro and FAQ with layout Main. Page Credits uses layout Plain. Control change detection with saved content fingerprints.

## Build and check

1. Run once and create three rendered pages with titles.
2. Change FAQ content: dry run lists FAQ only, then apply and see FAQ rebuilt.
3. Change Main: rebuild Intro and FAQ while keeping Credits unchanged.
4. Remove Credits: delete its output and leave the other two.

## Hints

- Track the previous source-to-output mapping for deletions.

## Extra challenge

Add nested partials and surface missing dependencies.
