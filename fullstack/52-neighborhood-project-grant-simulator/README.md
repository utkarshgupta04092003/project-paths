# 52. Neighborhood Project Grant Simulator

Build a site that reviews made-up neighborhood proposals and shares out a pretend budget. It helps applicants see why they were funded or not.

**Time:** about 30–40 hours

Before you start, you should know how to limit which records each user can read, calculate rankings, and keep a history of changes.

## What to build

- Applicants submit a title and a requested amount above zero. A coordinator assigns two different reviewers to each proposal.
- A reviewer sees only assigned proposals and gives Impact and Feasibility whole scores from 1 to 5. A review is final. Nobody else's scores are shown to reviewers.
- Review total = 2 × Impact + Feasibility. Proposal score = average of two review totals. With fewer than two valid reviews it is **Incomplete** and unranked.
- Rank by score, then average Impact, then earlier submission.
- A reviewer can declare a conflict of interest on an assigned proposal. Their review is kept but marked **Excluded**, the place opens, and they cannot be assigned to it again. Other reviews stay.
- The coordinator can finalize only when nothing is Incomplete. In rank order, fund each proposal whose full amount still fits, and skip those that do not. Nothing changes afterward.
- Applicants see only their own score, rank, and reason, without reviewer names. The server enforces all of this.

Use simple test accounts: Cora (coordinator), Ivo, Mei, and Sol (reviewers), and Tara, Uma, and Vik (applicants). The budget is 800 pretend credits.

## Sample proposals and scores

Submit in this order. Scores are Impact / Feasibility.

| Proposal | Applicant | Amount | First review | Second review |
| :--- | ---: | ---: | ---: | ---: |
| P1 Bench repairs | Tara | 400 | Ivo 4 / 3 | Mei 4 / 5 |
| P2 Seed library | Uma | 500 | Mei 5 / 2 | Sol 5 / 2 |
| P3 Crossing mural | Vik | 300 | Ivo 3 / 5 | Sol 3 / 4 |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Submit the three proposals and assign the reviewers. Assigning Ivo twice to P1 is rejected. Ivo sees only P1 and P3.
2. Enter every score except Sol's for P3. P2 and P1 both score 12; P2 ranks first on Impact (5 against 4). P3 is Incomplete and finalizing is refused. From Ivo's session, request Mei's P1 review straight from the server (skipping the page). It is refused. An Impact of 6 is rejected. Sol then scores P3: 10.5.
3. Sol declares a conflict on P3. P3 is Incomplete, and Sol's review shows Excluded to Cora. Cora cannot assign Sol or Ivo to the open place, and assigns Mei. In two sessions as Mei, submit Impact 2, Feasibility 5 at the same moment. One review is saved. P3 scores 10.
4. Cora finalizes. P2 is funded (300 left). P1 is not: it needs 400. P3 is funded (0 left). Tara sees that reason and no other proposal. Send Ivo's P1 score change straight to the server: rejected. Restart and recheck.

## Hints

- Calculate results from the valid reviews rather than editing totals by hand.
- What may each role receive, even in hidden page data?

## Extra challenge

Let the coordinator draft a feedback letter from review comments they have approved.
