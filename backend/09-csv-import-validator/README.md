# 09. CSV Import Validator

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Check a large file in sections and report bad rows with their line numbers.

## Sample setup

Use a CSV with Name and Quantity columns. Include Tea 3, Rice -1, and a row with a missing name.

## Build and check

1. Accept the header and report the two bad rows with their exact line numbers.
2. Process a much larger file in chunks and report the same counts as a small manual check.
3. Load a malformed header. Stop with a clear message before treating any row as valid.

## Hints

- Keep the original line number while parsing chunks.

## Extra challenge

Add a mode that saves good rows while returning a separate report of rejected rows.
