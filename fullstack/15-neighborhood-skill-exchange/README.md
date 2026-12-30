# 15. Neighborhood Skill Exchange

Build a board where neighbors offer skills, ask for help, and agree on a time to meet. It helps people find each other without double-booking anyone.

**Time:** about 20–26 hours

Before you start, you should know how to link records between users, compare time ranges, and check the signed-in user on the server.

## What to build

- A person can post an offer or a request. Each has a skill from a fixed list (Bike repair, Sewing) and a short, non-blank description.
- A request shows offers with the same skill from other people, or "No matches yet".
- The requester can propose a one-hour session with a matching offer by choosing a date and start time. It is **Proposed** until the offer's owner accepts (**Agreed**) or declines (**Declined**). Only those two people see it.
- Two sessions conflict if their times overlap. One may start exactly when another ends. The server refuses a proposal or acceptance that conflicts with an Agreed session of either person. A refused acceptance leaves it Proposed.
- Proposed sessions do not block time. Once a request has an Agreed session, it takes no more proposals, and its other proposals become Declined.
- The server enforces these rules, even for simultaneous actions. Everything stays after a reload or restart.

Use simple test accounts for Noor, Dev, Mira, and Lee.

## Sample posts

| Post | Owner | Skill | Description |
| :--- | ---: | ---: | :--- |
| Offer O1 | Noor | Bike repair | I fix gears and tyres. |
| Offer O2 | Mira | Sewing | I mend small tears. |
| Request R1 | Dev | Bike repair | My chain keeps slipping. |
| Request R2 | Lee | Bike repair | I have a flat tyre. |
| Request R3 | Dev | Sewing | My backpack is torn. |
| Request R4 | Noor | Sewing | My jacket needs a patch. |

## Build and check

Give each person their own browser session (a window with a separate sign-in). All sessions are on 2027-07-10.

1. Add the posts. R1 matches only O1. Dev proposes R1 with O1 at 10:00. Noor and Dev see it; Lee does not. From Dev's session, send a request straight to the server (skipping the page) to accept it. It is refused.
2. Lee proposes R2 with O1 at 10:30. Noor accepts Dev's session, which shows as Agreed, 10:00 to 11:00, for both. Noor tries to accept Lee's and is refused. She declines it.
3. Lee proposes 10:30 again and is refused. He proposes 11:00, and Noor accepts. Dev proposes R3 with O2 at 10:30 and is refused, then proposes 14:00. Noor proposes R4 with O2 at 14:30. Restart the server: two sessions are Agreed and two are Proposed.
4. In two sessions as Mira, accept Dev's in one and Noor's in the other at the same moment. Exactly one is Agreed. The other stays Proposed, and accepting it again is refused.

## Hints

- Try your overlap test on times that only touch.
- A person can be the helper in one session and the learner in another.

## Extra challenge

Let offers list the weekdays they are free, then search offers by a chosen day.
