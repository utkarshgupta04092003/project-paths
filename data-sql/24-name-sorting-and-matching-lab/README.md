# 24. Name Sorting and Matching Lab

Build a tool that sorts a club's member names in two ways and finds entries that may be the same person. It helps whoever keeps the list stop adding people twice.

**Time:** about 7–10 hours

Before you start, you should know grouped queries and that text is stored as numbers called **code points** (Unicode).

## What to build

- Load the names. Trim outer spaces and make repeated spaces single. Reject an empty name.
- Apply **NFC**, a standard form that stores a letter and its accent as one code point where possible. Without it, two names can look equal and differ.
- **Exact order:** by code point of the cleaned name, then ID.
- **Match key**, made in this order: simple lowercase (not "case folding"); split letters from accents (**NFD**) and drop the accents (U+0300 to U+036F); apply the replacements in the folds file; turn `-` into a space; delete `'` and `’`.
- **Friendly order:** by match key, then cleaned name by code point, then ID.
- Within one match key: two or more rows with the same filled birth year are `same person`. A row with a blank year is `unsure` if the key has other rows. Any other row is `alone`.
- Never change or delete the original names.
- Do not rely on your database's default sort for these orders. It differs between systems.

## Sample data

Files: [names.csv](names.csv), [folds.csv](folds.csv). Read both as UTF-8. In row 4 the accent is a separate code point (U+0301) after the `A`. Rows 3 and 4 look identical, but row 3 has 3 code points and row 4 has 4. Confirm this after loading.

## Build and check

1. Load and clean. Expect 21 names and 1 rejected (ID 22). Before NFC, row 3 is 4 bytes and row 4 is 5 bytes. After NFC they are equal. There are 19 different cleaned names.
2. Exact order gives these IDs: 1, 5, 12, 13, 21, 17, 14, 16, 15, 11, 19, 20, 10, 6, 7, 2, 9, 3, 4, 8, 18.
3. Friendly order gives: 1, 5, 2, 3, 4, 12, 13, 21, 9, 8, 17, 18, 14, 16, 15, 11, 10, 19, 20, 6, 7. There are 9 match keys.
4. Make the match report:

| Match key | Same person | Unsure | Alone |
| :--- | ---: | ---: | ---: |
| ana | 1, 2, 3 | 5 | 4 |
| ana maria | 12, 13 | none | none |
| bo | none | none | 21 |
| emile | 8, 9 | none | none |
| lukasz | 17, 18 | none | none |
| oneil | 14, 15 | 16 | none |
| soren | 10, 11 | none | none |
| strauss | 19, 20 | none | none |
| zoe | 6, 7 | none | none |

   Then run again with an empty folds file. There are now 12 match keys, and only 5 keys have a `same person` group. Explain why removing accents did not handle `ø`, `ł` and `ß`.

## Hints

- Print each name as a list of code points when two of them confuse you.
- Your language probably has a Unicode normalization function. Use it.
- Store the match key next to the name, not instead of it.

## Extra challenge

Sort with your database's language-aware collation (its built-in sorting rules) for two languages, and record where the orders differ from yours.
