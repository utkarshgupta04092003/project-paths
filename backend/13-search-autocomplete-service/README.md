# 13. Search Autocomplete Service

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Rank common prefixes and check that updates reach the index.

## Sample setup

Use Harbor, Harvest, and Garden. Give Harbor 30 uses and Harvest 10.

## Build and check

1. Search for har and return Harbor before Harvest. Check that matching ignores letter case.
2. Raise Harvest to 40 uses. Confirm that the new ranking appears when the index updates.
3. Search for an empty or unknown prefix. Return a clear default or empty result according to your rule.

## Hints

- Define a tie-break rule so rankings stay stable.

## Extra challenge

Show results that match whole words within multi-word names.
