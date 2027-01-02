# 23. Missing Submission Finder

Build a report that shows which homework each student still owes. It helps a teacher send reminders to the right people, and only to them.

**Time:** about 6–9 hours

Before you start, you should know joins (combining tables), grouped queries and `NULL` (the database's "no value").

## What to build

- Load four files. Load empty cells as `NULL`.
- A student is expected to hand in each assignment of their class if they joined on or before its due date. An excused pair (student and assignment) is not expected. A repeated excuse changes nothing.
- A submission counts if it has a file, a student and an assignment, and that pair is expected. Otherwise reject it with the first reason that fits: `no file`, `no student`, `no assignment`, `unknown student`, `unknown assignment`, `not expected`.
- Several counting rows for one pair are one submission, dated by the earliest date. On or before the due date is `on time`; after it is `late`.
- The report takes a report date. An expected pair without a submission is `missing` if its due date is before the report date, otherwise `open`.
- Show every student, even one who owes nothing. Sort by missing (most first), then student ID.
- Finding absent pairs is called an **anti-join**: rows on one side with no match on the other.

## Sample data

Files: [students.csv](students.csv), [assignments.csv](assignments.csv), [excused.csv](excused.csv), [submissions.csv](submissions.csv). Two students are both called Ana. Class C has no assignments.

## Build and check

1. Build the expected list. Expect 19 pairs before excuses and 17 after. S04 is expected to do H2 (joined on its due date) but not H1.
2. Check the submissions. Of 22 rows, 14 count and 8 are rejected: 6 `no file`; 10 `no student`; 21 `no assignment`; 13 `unknown student`; 22 `unknown assignment`; 11, 15 and 20 `not expected`. The 14 rows cover 11 pairs.
3. Report with date `2027-02-02`: 8 on time, 3 late, 6 missing.

| Student | Expected | On time | Late | Missing |
| :--- | ---: | ---: | ---: | ---: |
| S02 | 3 | 2 | 0 | 1 |
| S03 | 2 | 0 | 1 | 1 |
| S04 | 2 | 1 | 0 | 1 |
| S05 | 3 | 1 | 1 | 1 |
| S06 | 2 | 1 | 0 | 1 |
| S07 | 2 | 1 | 0 | 1 |
| S01 | 3 | 2 | 1 | 0 |
| S08 | 0 | 0 | 0 | 0 |

4. Run with date `2027-02-01`: missing drops to 4, and H6 is `open` for S05 and S07. Then try a shortcut on the raw table: class A students whose ID is `NOT IN` the student IDs of H3 submissions. It returns no rows. The right answer is S03 and S04. Find the row that causes this and write a query that is safe.

## Hints

- Build the expected list first and keep it as its own step.
- Ask what `S03 <> NULL` gives. It is neither true nor false.
- Reduce submissions to one row per pair before joining.

## Extra challenge

Write one short reminder message per student listing their missing titles, and none for students who owe nothing.
