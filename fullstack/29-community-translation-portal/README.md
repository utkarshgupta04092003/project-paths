# 29. Community Translation Portal

Build a portal where tourism signs are translated, reviewed, and published. It helps visitors read text that a second person has checked.

**Time:** about 20–28 hours

Before you start, you should know how to move a record through set states, keep its history, and check roles and ownership on the server.

## What to build

- A publisher assigns each sign to one translator. Translators see only their own assignments.
- A sign moves from **Unassigned** to **Assigned** to **In review**, then to **Approved** or **Changes requested** (which can be resubmitted). Only Approved signs can become **Published**.
- A translator can save a draft, then submit nonblank text as revision 1, 2, and so on. Text in review cannot change.
- A review names the revision it covers; an old number is rejected. Requesting changes needs a comment.
- Publishing uses exactly the approved text. A public page, without sign-in, shows only Published signs.
- Keep a history per sign of assignments, submissions, review decisions, and publication.
- The server allows one review decision per revision. Everything stays after a restart.

Use simple test accounts: Noa and Sami (translators), Rosa (reviewer), and Pavel (publisher).

## Sample signs

You do not need to know Spanish; copy the text. Sami's first attempt for Boats contains a deliberate mistake.

| Sign | English | Spanish to enter |
| :--- | :--- | :--- |
| Entrance | Museum entrance | Entrada del museo |
| Stones | Please do not touch the stones | Por favor, no toque las piedras |
| Boats | Boats leave every hour | First: Los barcos salen cada día. Second: Los barcos salen cada hora |

## Build and check

Give each person a separate browser session (a window with its own sign-in).

1. Pavel assigns Entrance and Stones to Noa, and Boats to Sami. Noa sees two signs and Sami one. The public page is empty. From Sami's session, send a draft for Stones straight to the server (skipping the page). It is rejected.
2. Sami saves the first Boats text, reloads, and submits it as revision 1. A direct request to edit it is rejected. Rosa's change request without a comment fails; with "The source says hour, not day" it succeeds. Sami submits the second text as revision 2. A direct approval naming revision 1 fails. Rosa approves revision 2.
3. From Sami's session, a direct publish request is rejected. Pavel publishes Boats. The public page shows only the "cada hora" text. A direct request to publish Entrance fails.
4. Noa submits Entrance. In two sessions as Rosa, at the same moment, approve revision 1 in one and request changes in the other. Exactly one decision is saved. The public page still has one sign. Restart the server. Boats has six history entries: assigned, submitted 1, changes requested, submitted 2, approved, published.

## Hints

- List who may make each move from each state.
- Keep submitted revisions unchanged instead of overwriting one text field.

## Extra challenge

Add a second language and a shared term list that warns when an approved place name is missing.
