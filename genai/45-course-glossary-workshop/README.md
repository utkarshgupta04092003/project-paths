# 45. Course Glossary Workshop

Build a tool that drafts glossary definitions from course notes and lets a teacher edit them before publishing. Students see only reviewed definitions, each with its source.

**Time:** about 8–11 hours

Before you start, you should know how to ask a language model for named fields, store versions of a record, and check that one piece of text appears inside another. Any local or hosted model is fine.

## What to build

- Accept notes with unique IDs and a list of terms. Skip blank terms. Treat `Variable` and `variable` as the same term.
- For each term, ask for `term`, `definition` (at most 30 words or null), `note_id` and `quote`.
- Require the requested term, an existing note, and a quote copied from it that contains the term (ignore capitals). `definition`, `note_id` and `quote` are either all filled or all null. Retry once, then show the term with an error.
- All null means `missing_evidence`. Such an entry stays a draft and cannot be published.
- A person can edit a draft definition (still at most 30 words) and publish it. Keep the model's text, the edits and every published version.
- Editing a published entry starts a new draft. Readers see the last published version until the new one is published. Publishing unchanged text creates no version.
- Keep entries, versions and states after a restart.

## Sample notes

| ID | Note |
| :--- | :--- |
| N1 | A variable is a name that refers to a value. The value can change while the program runs. |
| N2 | A constant is a name for a value that stays the same after it is first set. |
| N3 | An expression is a piece of code that produces a value, such as 2 + 3. |

Terms: `variable`, `constant`, `expression`, and later `recursion`, which no note explains.

## Build and check

1. Draft the first three terms. Expect N1, N2 and N3 in that order, all drafts, and an empty reader view.
2. Change the `variable` definition to "A name that refers to a value, which can change while the program runs." and publish. Readers see only this entry, as version 1 citing N1. Edit it again to "A name for a value that can change." without publishing. Readers still see version 1. Publish and expect version 2, with version 1 in the history. Publish again and expect no version 3.
3. Draft `recursion`. Expect `missing_evidence`, and check that publishing is refused. Readers still see one entry.
4. Feed the validator a made-up reply for `constant` citing N2 with the quote "A constant can never be changed by anyone." Then one for `variable` citing N9. Both are rejected. Restart and check that `variable` is still at version 2.

## Hints

- Store the model draft apart from the published definition.
- A real quote can still sit under a wrong definition. That is why a person reviews.

## Extra challenge

Let a teacher edit a note, and flag published entries whose quote no longer appears in it.
