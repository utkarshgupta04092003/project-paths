# 31. Phone Database Upgrade

Build a book lending app, then change how it stores data without losing anything. It helps users who update an app and expect their records to stay.

**Time:** about 10–15 hours

Before you start, you should know basic database tables and queries, and that a transaction is a group of changes that all happen or none do.

## What to build

- Version 1 stores loans: ID, book, friend name, date lent (`YYYY-MM-DD`) and returned (text). The app lists them and can add one.
- Version 2 adds a friends table. Trim names and treat capitals as equal. Number friends 1, 2, 3 in order of their lowest loan ID, keeping that loan's spelling. Loans point to a friend ID; blank names point to none.
- Version 3 turns returned into true or false: true only if the trimmed text is `yes`, ignoring capitals. It adds a due date, 14 days after lending, for open loans. Returned loans have none. An impossible lent date gets no due date and a **Check date** mark.
- Upgrade one version at a time. Each step, including the saved version number, is one transaction. Keep every loan ID; new loans get a higher ID than any before.
- A fresh install creates version 3 directly. A database from version 4 or later is left untouched, with **Please update the app**.
- A test screen loads the version 1 sample, can fail a chosen step after a chosen number of rows, shows the version and sets today.

## Sample version 1 rows

Quotes show the exact stored text.

| ID | Book | Friend | Lent | Returned |
| :--- | ---: | ---: | ---: | ---: |
| 1 | Dune | `"Asha"` | 2027-01-01 | `"yes"` |
| 2 | Emma | `"ben"` | 2027-01-05 | `""` |
| 3 | Kim | `" asha "` | 2027-01-20 | `""` |
| 5 | Ulysses | `"Ben"` | 2027-02-20 | `"YES"` |
| 8 | Beloved | `""` | 2027-02-28 | `""` |
| 9 | Walden | `"Chen"` | 2027-12-25 | `""` |
| 12 | Dracula | `"ASHA"` | 2028-02-20 | `""` |
| 13 | Heidi | `"chen"` | 2027-13-01 | `""` |
| 14 | Ivanhoe | `"Dee  "` | 2027-03-10 | `" yes "` |
| 20 | Matilda | `"   "` | 2027-03-11 | `"no"` |

## Build and check

1. Build version 1 and load the sample: 10 loans, with the IDs shown.
2. Upgrade to 2. Friends are 1 Asha, 2 ben, 3 Chen, 4 Dee. Asha has loans 1, 3, 12. Loans 8 and 20 have no friend.
3. Upgrade to 3. Loans 1, 5 and 14 are returned; seven are open. Due dates for 2, 3, 8, 9, 12 and 20: 2027-01-19, 2027-02-03, 2027-03-14, 2028-01-08, 2028-03-05, 2027-03-25. Loan 13 says Check date. With today 2027-02-03, only loan 2 is overdue (due before today).
4. Reload version 1 and fail step 2→3 after 5 rows: version 2, with version 2 data intact. Relaunch without the failure: the step 3 results. Launch again: nothing changes. Add a loan: ID 21. A fresh install is empty at version 3. Set the version to 4: the message shows and no data changes.

Run these on an emulator or simulator, installing the new app over the old one at least once.

## Hints

- Never edit an old upgrade step after release. Add a new one.
- Copy into a new table when your database cannot change a column in place.

## Extra challenge

Back up the database before upgrading and offer to export it if a step fails.
