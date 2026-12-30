# 14. Release Note Editor

Before you start, you should know how to send a request to a language model and check its response. Use any model that can handle the sample inputs.

## What to build

Turn tagged sample changes into a draft with links back to each change.

## Sample setup

Use three sample changes: fix print margins, add an export button, and rename an internal file.

## Build and check

1. Generate a short draft grouped into features and fixes.
2. Check that the first two entries link to the right change IDs and the internal rename is left out.
3. Give a change with a vague title and no details. Mark it for review instead of guessing its effect.

## Hints

- Use the supplied ID as the link target and let the model write only the summary.

## Extra challenge

Generate a version for users and a fuller one for maintainers.
