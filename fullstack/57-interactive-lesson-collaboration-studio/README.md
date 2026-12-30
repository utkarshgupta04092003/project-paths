# 57. Interactive Lesson Collaboration Studio

Build a studio where authors edit a lesson together, then a reviewer publishes it for learners. It helps a teaching team work at once without overwriting each other or exposing unfinished changes.

**Time:** about 40–55 hours

Before you start, you should know how to push live updates to browsers, save pending work locally, and handle conflicting edits.

## What to build

- A lesson has three blocks with stable IDs: title, example, and quiz. A quiz has a question, two to four different choices, and one correct answer. Reject blank or invalid values.
- Each block has a version. A save based on an old version is a **Conflict**: show both texts and let the author keep the saved one or replace it with theirs.
- Saves to different blocks both succeed and appear to other authors within 2 seconds, without erasing unsaved typing.
- An **Offline** switch keeps edits in the browser, even after reload, until reconnection.
- The whole draft has a number, starting at 1 and rising with each saved change. A reviewer previews and publishes one draft number. If it is no longer current, reject the publish.
- Learners see only the latest published revision and can answer its quiz. Do not send them the correct answer in page data. Published revisions never change.
- The server enforces roles and rules. Drafts and revisions survive restarts.

Use simple test accounts: Lina and Marco (authors) and Noa (reviewer). Learners need no account.

## Sample lesson (draft 1)

- **Title:** Plant Basics
- **Example:** A bean seed in damp cotton sprouts in a few days.
- **Quiz:** What does a seed need to sprout? Choices: Water (correct), Glitter, Sand.

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Noa publishes draft 1 as revision 1. A learner choosing Water is correct; Sand is not. With both editors open, Lina changes the title to "Plant Basics: Seeds" and Marco changes "cotton" to "paper towel". Both see both changes; this is draft 3. Learners still see revision 1.
2. Noa previews draft 3. Marco changes the question to "What helps a seed sprout?" (draft 4). Noa's publish of draft 3 is rejected. She previews draft 4 and publishes revision 2.
3. Marco goes Offline and changes the example to "A pea seed in damp soil sprouts in about a week." Lina saves "A bean seed in damp soil sprouts in about a week." (draft 5). Marco reconnects and sees both; the draft stays 5. He replaces hers with his (draft 6). Learners still read "paper towel".
4. From Lina's session, send a publish request straight to the server (skipping the page): rejected. Send a quiz with no correct answer the same way: rejected. Restart. Noa publishes draft 6 as revision 3. Learners see the pea example.

## Hints

- Keep working blocks separate from published copies.
- What should happen to an incoming update for the block you are typing in?

## Extra challenge

Let a reviewer compare two published revisions block by block.
