# 28. Document Evidence Table

Build a table that compares what several documents claim, with a short quote behind every value. It helps a researcher spot disagreements and gaps.

**Time:** about 8–11 hours

Before you start, you should know how to ask a language model for a list of named fields, match text exactly, and convert written dates and numbers into one format. Any local or hosted model is fine.

## What to build

- Load reports and questions, each with an ID. Skip blank reports and report them.
- Ask for one cell per report and question: `report_id`, `question_id`, `value`, and `quote`. A value is a date (year-month-day), a whole number, or null. The quote is at most 20 words.
- Check that every pair appears exactly once. A quote must appear exactly in that report. Value and quote are both null or both filled.
- In code, confirm that each value appears in its quote. Accept commas in numbers and the words one to ten.
- Show null as `not stated`. Label each row `differs` (unequal values exist), `agrees` (two or more equal values), `one source`, or `no data`.
- Selecting a cell highlights its quote in the report. If a reply fails a check, retry once, then show an error instead of a partial table.

## Sample reports

| ID | Text |
| :--- | :--- |
| R1 | The Larkspur Hub opened on 3 March 2025. It has 6 staff. It opens 5 days a week. It recorded 1,200 visits in its first month. |
| R2 | Doors at the Larkspur Hub opened on 10 March 2025. A team of 6 people works there. It is open five days each week. |
| R3 | The hub opened on 3 March 2025. Eight staff work there. About 950 people visited in the first month. |

| Question ID | Question |
| :--- | :--- |
| Q1 | Opening date |
| Q2 | Number of staff |
| Q3 | Visits or visitors in the first month |
| Q4 | Days open each week |
| Q5 | Yearly budget |

## Build and check

1. Build the table. Check for 15 cells: 10 filled and 5 `not stated`. Q1 is 2025-03-03, 2025-03-10, and 2025-03-03. Q2 is 6, 6, and 8.
2. Check the labels. Q1, Q2, and Q3 are `differs`. Q4 is `agrees`, with 5 from R1 and R2. Q5 is `no data`. Open every quote and read it.
3. Delete R1's last sentence and rebuild. Q3 is now `one source`, with 950 from R3, and there are 9 filled cells.
4. Feed your validator a made-up cell giving R2 the value 1200 with R1's visit sentence. Then give R1 a staff value of 7 with the quote "It has 6 staff." Check that both are rejected.

## Hints

- Ask about one report at a time, so quotes are less likely to mix.
- A real quote can still be the wrong evidence. "5 days" does not answer a staff question.

## Extra challenge

Let a reviewer correct a cell. Keep the original value, show both, and recalculate the row label.
