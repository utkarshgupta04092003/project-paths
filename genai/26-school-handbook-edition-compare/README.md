# 26. School Handbook Edition Compare

Build a question tool for two editions of a school handbook. It helps families get the rule for the right year and see what changed.

**Time:** about 8–11 hours

Before you start, you should know how to store text sections with IDs, find a four-digit year in a question, and check a language model's named fields. Any local or hosted model is fine.

## What to build

- Choose editions in code. Use each year written in the question. With no year, use 2026, the current edition, and say so. A "Compare editions" option uses both.
- For a year you do not have, say so and call no model. Ignore blank questions.
- Send only the chosen editions. Ask for one result per edition: `edition`, `found`, `section_id`, `quote`, and `answer` (at most 25 words).
- Check that editions match those sent, with none missing or repeated. A found result needs a real section in that edition, an exact quote from it, and no number in the answer, apart from the edition year, that the quote lacks. If `found` is false, the ID and quote are null.
- When comparing, your code labels the two cited sections `same`, `changed`, or `only in one edition`. If neither is found, say so.
- If a reply fails a check, retry once, then show the edition's section list and an error.

## Sample handbooks

| Section ID | 2025 text | 2026 text |
| :--- | :--- | :--- |
| S1 | The library is open from 08:00 to 16:00. | The library is open from 08:00 to 17:30. |
| S2 | Phones stay in bags during lessons. | Phones stay in bags during lessons. |
| S3 | Lost property is kept for 30 days. | Lost property is kept for 20 days. |
| S4 | (no such section) | Water bottles are allowed in classrooms. |

## Build and check

1. Ask "When did the library close in 2025?" Expect 16:00, citing 2025 S1. Ask "When does the library close?" Expect 17:30, clearly marked as 2026.
2. Compare "How long is lost property kept?" Expect 30 days for 2025 and 20 for 2026, marked `changed`. Compare "Can phones be used in lessons?" Expect `same`.
3. Compare "Can I take a water bottle to class?" Expect only 2026 S4. Ask "What was the rule for lost property in 2024?" and check that no model call happens. Ask "What is the school uniform?" Expect `found` false.
4. Feed your validator a made-up reply to the first question that cites 2025 S1 with the quote "open from 08:00 to 17:30". Check that it is rejected.

## Hints

- Keep the edition and section ID together. `S1` alone names two different texts.
- Comparing whole section texts is simple and needs no model.

## Extra challenge

Add an edition where one section gets a new ID but keeps its words. Report it as moved, not removed and added.
