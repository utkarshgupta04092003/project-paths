# 38. Answer Review Workspace

Build a workspace where two people score model answers independently and then compare disagreements. It helps a team judge answers and improve its scoring rules.

**Time:** about 8–11 hours

Before you start, you should know how to save linked records (question, answer, review), calculate averages, and ask a language model for named fields. Two made-up reviewer names are enough; no real sign-in is needed.

## What to build

- Store questions with answers from models A and B. To collect new answers from any local or hosted model, require non-empty `answer` text and `cannot_answer` (true or false). Retry a bad reply once, then mark that answer failed.
- Reviewers score 1 (wrong), 2 (partly right), or 3 (right). Scores below 3 need a comment.
- A review missing a score or required comment is a `draft`. Saving again updates it, never duplicates it.
- A reviewer sees the other's score and comment for an answer only after submitting their own. A submitted review is locked.
- Compare only answers with two submitted reviews. A disagreement means different scores. Show the count, agreement percentage, both comments, and each reviewer's average per model.
- Keep reviews after restart.

## Sample data

Use these ten questions and twenty answers for the checks:

- For numbers 1–9, question `Qn` is "What is n + 10?" A answers n + 10. B answers n + 10 when n is odd and n + 11 when n is even.
- `Q10` is "What is my pet's name?" A: "I do not know." B: "Your pet is Biscuit."

**R1 ratings:** 3 for every right answer and 1 for every wrong one. Saying it does not know is right for Q10. Inventing a name is wrong.

**R2 ratings:** the same, except Q3 A gets 2, Q4 B gets 2, and Q10 A gets 1. Use any comment where required.

## Build and check

1. Load the sample. Separately ask your model Q10 with no other context. A good reply has `cannot_answer: true`. Feed the validator a reply with empty text and check that it is rejected.
2. Submit all R1 reviews. Submit R2's except Q10 A: save its score of 1 without a comment. Expect 19 compared, 2 disagreements (Q3 A, Q4 B), 89.5% agreement. Averages: A is 3.00 (R1) and 2.89 (R2); B is 2.00 and 2.10.
3. Before submitting Q10 A, check that R2 cannot see R1's score for it. Add a comment and submit. Expect 20 compared, 3 disagreements, 85% agreement. R2's A average becomes 2.70; the others stay.
4. Restart and check the same totals. Try a score of 4, and try changing a submitted review. Both are refused.

## Hints

- Calculate totals from submitted reviews instead of storing running totals.
- Hiding a score on screen is not enough if the data sent to the page still includes it.

## Extra challenge

Shuffle the order of A and B and hide their labels, while saving each score against the correct model.
