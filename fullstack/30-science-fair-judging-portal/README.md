# 30. Science Fair Judging Portal

Build a portal where judges score projects and settle ties. It helps an organizer publish results that anyone can trace back to stated rules.

**Time:** about 20–28 hours

Before you start, you should know how to save drafts and final records, calculate rankings, and limit what each role can read and change.

## What to build

- The organizer assigns judges to projects. A rubric (scoring sheet) has Question, Method, and Presentation, each a whole number from 1 to 5.
- A judge can save a partial draft. Submitting needs all three scores and locks them. Judges cannot see each other's scores.
- A project is **Incomplete** until every assigned judge submits. Show how many have; never count a missing score as zero.
- Once all projects are complete, rank by total points from all judges, then total Method points.
- If still tied, one judge proposes an order with a reason. The other confirms or turns it down. Only one proposal can be waiting.
- Only the organizer can publish, after all projects and ties are settled. Results, visible to every account, show totals and what decided each place.
- The server enforces these rules. Everything stays after a restart.

Use simple test accounts: Ola (organizer), and Mara and Neil (judges).

## Sample scores

Both judges are assigned to all three projects. Scores are Question / Method / Presentation.

| Project | Mara | Neil |
| :--- | ---: | ---: |
| Solar Oven | 4 / 5 / 3 | 4 / 4 / 4 |
| Plant Light | 5 / 3 / 4 | 4 / 4 / 4 |
| Paper Bridge | 4 / 4 / 4 | 5 / 3 / 4 |

## Build and check

Give each person a separate browser session (a window with its own sign-in).

1. Ola assigns the projects. A score of 6 is rejected. Mara submits all three. Neil submits Solar Oven and Plant Light. For Paper Bridge, he saves only Question 5; submitting it fails. His page shows none of Mara's scores.
2. Ola sees Solar Oven at 24 total, 9 Method; Plant Light at 24 and 7; Paper Bridge Incomplete, 1 of 2. Publishing is rejected. Send these straight to the server (skipping the page): Neil changing his Solar Oven score, and Mara asking for Neil's draft. Both are rejected.
3. Neil completes Paper Bridge and submits: it has 24 total, 7 Method. Solar Oven ranks first on Method. The other two await the judges, so publishing still fails. Mara proposes Paper Bridge second: "Its test was repeated three times." Her direct request to confirm it is rejected. Neil confirms.
4. From Neil's session, a direct publish request is rejected. Ola publishes. Mara and Neil see Solar Oven first (Method), Paper Bridge second, and Plant Light third (judges' decision, with the reason). Restart the server and check again.

## Hints

- Keep each judge's scores as separate records and calculate totals from them.
- A tie decision is its own record, with a proposer, a confirmer, and a reason.
- Decide what each role may receive before and after publishing.

## Extra challenge

Let a judge declare a conflict of interest, and have the organizer assign a replacement judge.
