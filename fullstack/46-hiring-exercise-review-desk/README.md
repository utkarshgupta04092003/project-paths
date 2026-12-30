# 46. Hiring Exercise Review Desk

Build a desk where reviewers score practice submissions and a coordinator publishes summaries. It helps a team judge work consistently and keep reviews independent.

**Time:** about 30–42 hours

Before you start, you should know how to link related records, limit access to individual records on a server, and keep old versions of data.

## What to build

- A coordinator adds submissions and assigns reviewers, once per reviewer per submission. Reviewers see only their assignments and their own reviews.
- A **rubric** is a list of criteria with maximum scores. Changing it creates a new version. Each assignment keeps the version current when it was made.
- A review needs a whole score for each criterion, from 0 to its maximum, and a comment. Blank or out-of-range entries are rejected. A submitted review is final.
- Each review's percentage is its total divided by the maximum. A submission's summary is the average of these percentages, rounded to one decimal place only at the end.
- The coordinator can publish only when a submission has at least one assignment and every assigned review is submitted. A second publish changes nothing, and new assignments are then refused.
- A public results page shows only published candidate names and summaries, with no comments or reviewer names.
- The server enforces these rules. Data survives a restart.

Use test accounts for Hana (coordinator), and Raj and Bea (reviewers). All candidates are made up.

## Sample data

Version 1 has Correctness (maximum 5) and Clarity (5). Version 2 has Correctness (10) and Clarity (5).

| Submission | Candidate | Answer to "How would you find duplicate names?" |
| :--- | :--- | :--- |
| S-1 | Alex Reed | Sort the names, then compare neighbors. |
| S-2 | Jordan Pike | Keep a list of names already seen. |
| S-3 | Sam Okoro | Count each name and report counts above one. |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. With rubric version 1, Hana adds all three and assigns S-1 and S-2 to both reviewers. Raj sees only those two. Publishing S-1 is refused.
2. Raj tries scoring Correctness 6, which is rejected, then submits 4 and 3 with a comment. From Bea's session, request Raj's review straight from the server (skipping the page). It is refused. Bea submits 5 and 4. Hana sees both comments and publishes S-1: 80.0%.
3. Raj submits 3 and 3 for S-2. Hana creates version 2 and assigns S-3 to both. Bea's S-2 still uses version 1; she submits 4 and 3. For S-3, Raj submits 8 and 4, and Bea 7 and 4. All reviews need comments.
4. In two sessions as Hana, publish S-2 at the same moment. It appears once, at 65.0%. From Raj's session, send a publish request for S-3 straight to the server. It is refused. Restart, then Hana publishes S-3: 76.7%. S-1 still shows scores out of 5 and 80.0%.

## Hints

- What must a saved score remember to make sense later?
- Hiding a review on the page does not protect it.

## Extra challenge

Flag submissions whose two percentages differ by 20 points or more before publication.
