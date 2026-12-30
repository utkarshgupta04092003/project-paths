# 33. Personal Writing Coach

Build a coach that scores a short paragraph against a rubric (a list of marking rules) and quotes the draft to explain each score. It helps students revise their own writing.

**Time:** about 6–9 hours

Before you start, you should know how to count words, check that one text appears inside another, and ask a language model for named fields. Any local or hosted model is fine.

## What to build

- Accept a draft of at most 200 words. A blank or longer draft gets a message and no model call.
- Ask for exactly one result each for `Claim`, `Evidence`, and `Clarity`: `score` (1, 2, or 3), `quote`, `comment` (at most 30 words), and `next_step` (at most 20 words).
- Each quote must appear exactly in the current draft. It may be null only when Claim or Evidence scores 1, meaning there is nothing to quote.
- Code adds the total out of 9. The coach suggests a next step but never rewrites the draft.
- Save each draft version with its feedback and show changes in score. Submitting unchanged text shows the saved result without a new call.
- If a reply fails a check, retry once, then keep the draft and show an error without scores.

## Sample rubric

| Criterion | 1 | 2 | 3 |
| :--- | :--- | :--- | :--- |
| Claim | No opinion stated | Opinion is vague | One clear opinion |
| Evidence | No fact or example | Support is weakly linked | A fact or example supports the claim |
| Clarity | Two or more vague sentences | One vague sentence | Every sentence is specific |

## Sample drafts

**Draft A:**

> Our school should open the library on Saturdays. In a class poll, 18 of 25 students said they have no quiet place to study at weekends. Things would be better and stuff.

**Draft B:** Draft A without its second sentence.

**Draft C:**

> The library has shelves and chairs. It has two windows.

## Build and check

1. Score Draft A. Expect three results. Claim should score 3, Evidence 2 or 3, and Clarity 2, quoting from the last sentence.
2. Score Draft B as a revision. Evidence should be 1 with a null quote. Clarity should stay 2. The view shows Evidence going down.
3. Score Draft C, which states no opinion. Claim should be 1 with a null quote, not an opinion invented for the student. Then submit a blank draft and check that no model call is made.
4. Feed your validator three made-up replies for Draft B: one quoting "18 of 25 students", one giving Claim a score of 4, and one without Clarity. Check that all are rejected.

## Hints

- Send the rubric with every request, so each score has the same meaning.
- A real quote can still be a poor reason. Read the comments yourself.

## Extra challenge

Let a teacher edit the rubric, rescore a saved draft, and see old and new scores side by side with the rubric version.
