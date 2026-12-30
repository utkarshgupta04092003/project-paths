# 03. Library Loans Database

Design a database that tracks which copy of a book is with which member. It helps a small library stop double lending and chase late books.

**Time:** about 8–12 hours

Before you start, you should know how to link tables with keys, write joins and grouped queries, and use a transaction (several changes that all happen or none do).

## What to build

- Store members, book titles, physical copies, and loans. A title can have several copies.
- Borrowing sets the due date to 14 days after the loan date. An empty return date means the loan is open.
- Refuse a loan if the copy is already out, the member has 2 open loans, or the member has an overdue one. A loan is overdue only when the given date is after its due date.
- A copy can never have two open loans, even when two requests arrive together.
- Returning sets the return date once. Returning a closed loan is refused.
- A fine is 1 coin for each day after the due date, up to the return date or the report date.
- Reports take the date as input: overdue loans, available copies per title, fines per member, and loans per title.

## Sample data

Members: M1 Ana, M2 Bilal, M3 Chen, M4 Dana.

| Copy | Title |
| :--- | ---: |
| C1 | Tidal Maps |
| C2 | Tidal Maps |
| C3 | The Quiet Orchard |
| C4 | Rust and Rain |
| C5 | Paper Moons |

Load this history directly. All dates are in 2030.

| Loan | Copy | Member | Loaned | Due | Returned |
| :--- | ---: | ---: | ---: | ---: | ---: |
| L1 | C1 | M1 | May 1 | May 15 | May 10 |
| L2 | C3 | M2 | May 2 | May 16 | May 19 |
| L3 | C4 | M3 | May 3 | May 17 | open |
| L4 | C1 | M2 | May 11 | May 25 | open |
| L5 | C2 | M1 | May 6 | May 20 | open |
| L6 | C3 | M1 | May 19 | June 2 | open |

## Build and check

1. Create the tables and load the data. Expect 4 open loans. Loans per title: Tidal Maps 3, The Quiet Orchard 2, Rust and Rain 1, Paper Moons 0.
2. Report on May 20. Only L3 is overdue, by 3 days. Only Paper Moons has an available copy. Fines are Bilal 3 and Chen 3.
3. On May 20, try in order: Dana borrows C1, Ana borrows C5, Chen borrows C5, then Dana borrows C5. The first three are refused for copy out, loan limit, and overdue. The fourth succeeds, due June 3.
4. Return L3 on May 21. From two database connections, have Chen and Dana borrow C4 at the same moment. Exactly one succeeds, due June 4. Restart and report on May 21: 5 open loans, no available copies, and only L5 overdue, by 1 day. Total fines are 8. Returning L3 again is refused.

## Hints

- Ask which rules one row can check and which need other rows.
- A unique rule that covers only open loans can stop double lending. If your database lacks one, lock the copy first.

## Extra challenge

Add a waiting list. A returned copy is held for the first member waiting.
