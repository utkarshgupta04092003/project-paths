# 11. Survey Pivot Report

Build a report that turns a long list of survey answers into one table: a row per school club and a column per activity. It helps a student council decide what each club wants to do next term.

**Time:** about 6–9 hours

Before you start, you should know joins (combining tables), grouped queries, and `CASE` (an if-then inside a query).

## What to build

- Load clubs, activities and responses. An answer is `yes`, `no`, or blank (an empty cell).
- Reject a response with an unknown club, unknown activity, or any other answer. A rejected row never replaces another row.
- A voter may change their mind. For the same voter, club and activity, only the valid row with the highest `response_id` counts, even if it is blank.
- Show every club, sorted by name, with its `yes` count for each activity, then its total `no` and blank counts.
- Approval is yes ÷ (yes + no), as a percentage with one decimal, halves up. With no yes or no, show `no data`.
- The top activity has the most `yes` answers. On a tie, use the one listed first in the activities file. With no `yes`, show `none`.
- Add a total row. The activity columns must follow the activities file: adding an activity must not mean writing a new query by hand.

## Sample data

Files: [clubs.csv](clubs.csv), [activities.csv](activities.csv), [votes.csv](votes.csv). Clubs are Art, Chess, Dance and Music. Activities, in order, are Trip, Show and Workshop.

```csv
response_id,voter,club,activity,answer
1,Ana,Art,Trip,yes
2,Ben,Art,Trip,no
3,Cal,Art,Trip,yes
4,Ana,Art,Show,yes
5,Ben,Art,Show,yes
6,Cal,Art,Workshop,
7,Dev,Chess,Trip,yes
8,Eli,Chess,Trip,yes
9,Dev,Chess,Show,no
10,Eli,Chess,Workshop,yes
11,Fay,Chess,Workshop,yes
12,Ben,Art,Trip,yes
13,Gus,Music,Show,yes
14,Hal,Music,Show,no
15,Ivy,Music,Workshop,yes
16,Gus,Music,Trip,
17,Dev,Chess,Trip,
18,Ana,Music,Trip,no
19,Jo,Swim,Trip,yes
20,Hal,Music,Dinner,yes
21,Cal,Art,Workshop,no
22,Hal,Music,Show,yes
23,Kim,Art,Show,maybe
24,Fay,Chess,Show,yes
```

## Build and check

1. Load and validate. Expect 24 responses: 21 valid, and 3 rejected (IDs 19, 20, 23).
2. Keep the latest answers. Expect 17. IDs 2, 6, 7 and 14 were replaced.
3. Build the report:

| Club | Trip | Show | Workshop | No | Blank | Approval | Top |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Art | 3 | 2 | 0 | 1 | 0 | 83.3 | Trip |
| Chess | 1 | 1 | 2 | 1 | 1 | 80.0 | Workshop |
| Dance | 0 | 0 | 0 | 0 | 0 | no data | none |
| Music | 0 | 2 | 1 | 1 | 1 | 75.0 | Show |
| Total | 4 | 5 | 3 | 3 | 2 | 80.0 | Show |

4. Add `Dinner` as the fourth activity, add response `25,Jo,Music,Workshop,yes`, and run everything again. ID 20 is now valid, so 19 answers survive. A Dinner column appears, with 1 for Music and 0 elsewhere. Music has Show 2 and Workshop 2, so its top stays Show, and its approval is 83.3. The Workshop total is 4.

## Hints

- Remove replaced answers in one named step before you count anything.
- Start from the club list, so a club without answers cannot disappear.
- If your database cannot create columns by itself, let a small program write the query text from the activities file.

## Extra challenge

Save the report as a CSV file, then turn it back into one row per club and activity (an "unpivot") and check the counts match.
