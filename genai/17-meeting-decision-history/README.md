# 17. Meeting Decision History

Build a tool that collects decisions from dated meeting notes and shows when a later one changed an earlier one. It helps club members find the current rule and how it came about.

**Time:** about 7–10 hours

Before you start, you should know how to store dated records, sort and group them, and ask a language model for named fields. Any local or hosted model is fine.

## What to build

- Accept notes with a unique ID, date, group, and text. Reject a repeated ID. Skip blank text without calling the model.
- Ask for `decisions`, each with `note_id`, `topic` (`meeting_day`, `room`, or `budget`), `value`, and `quote`. Questions and ideas are not decisions, so the list may be empty.
- Check that the note was sent, the topic is allowed, and the quote appears exactly in it. A meeting day must be a weekday named in the quote. Retry once, then mark the note for manual review.
- Code takes group and date from the note. Sort by date, not by the order notes were added.
- For each group and topic, the latest dated decision gives the current value, with earlier values listed below it. Two different values on that latest date show "needs review" and both values.
- With no decision, show "No decision recorded". Keep notes and history after a restart.

## Sample notes

| ID | Date | Group | Text |
| :--- | ---: | :--- | :--- |
| N1 | 2026-05-01 | Robotics Club | We will meet on Mondays. |
| N2 | 2026-05-05 | Robotics Club | The weekly meeting moves from Monday to Thursday. |
| N3 | 2026-05-08 | Garden Group | We will meet on Fridays. |
| N4 | 2026-05-12 | Robotics Club | Someone asked about Tuesdays. No decision was made. |
| N5 | 2026-05-05 | Robotics Club | We will meet on Wednesdays. |

## Build and check

1. Add N2, then N1. Expect two decisions, shown with their dates and quotes, with May 1 before May 5.
2. Look up the Robotics Club meeting day. Expect Thursday from N2, with a link to the earlier Monday decision in N1.
3. Add N3 and N4. Robotics stays Thursday with two history entries. Garden Group shows Friday. N4 adds nothing. Look up the Robotics budget and expect "No decision recorded".
4. Feed your validator a made-up reply giving `Wednesday` for N1 with the quote "We will meet on Mondays.", and one citing N9. Reject both. Then add N5. Expect "needs review" with Thursday and Wednesday, and Monday still in the history.

## Hints

- Send one note at a time. Let your code decide what replaces what.
- "From Monday to Thursday" names two days. Ask for the new one, then read the result.

## Extra challenge

Let a reviewer cancel a decision without deleting it. The current value must then update.
