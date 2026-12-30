# 21. Chart Explanation Assistant

Build a tool that describes a bar chart in plain words and checks every reported number against the data. It helps readers who find charts hard to read.

**Time:** about 6–9 hours

Before you start, you should know how to ask a language model for named fields (such as JSON), compare lists, and pick numbers out of a sentence. Any local or hosted model is fine.

## What to build

- Accept a chart title, a unit (or null), labelled bar values, and an optional question. With no bars, repeated labels, or a value that is not a number, show an error and call no model.
- Ask for `summary` (at most 50 words), `highest` and `lowest` (lists of labels), `differences` (each with `first`, `second`, and `value`), `unit` (text or null), and `answerable` (false only when the data cannot answer the question).
- Check that `highest` and `lowest` contain exactly the right labels, including all ties. Each difference must be the gap between those two bars, never negative.
- Check that `unit` matches the input. Each number written with digits in `summary` must be a bar value or a listed difference.
- Always show the data table. If a reply fails a check, retry once, then show only the table and an error.

## Sample charts

**Chart A: Club attendance.** Unit: students.

| Day | Value |
| :--- | ---: |
| Monday | 12 |
| Tuesday | 18 |
| Wednesday | 15 |

**Chart B: Team scores.** Unit: none.

| Team | Value |
| :--- | ---: |
| Red | 40 |
| Blue | 25 |
| Green | 40 |

**Chart C: Empty week.** A title and no bars.

## Build and check

1. Describe Chart A with no question. Check for `highest` Tuesday only, `lowest` Monday only, unit `students`, and `answerable` true.
2. Ask "How many more students came on Tuesday than on Monday?" Check for a difference of 6 between those days. Then ask "How many came on Thursday?" Check that `answerable` is false and no Thursday figure is given.
3. Describe Chart B. Check for `highest` Red and Green, `lowest` Blue, and a null unit. Read the summary to see that it names no unit such as "points". Load Chart C and check that no model call is made.
4. Feed your validator a made-up reply for Chart A: `highest` Wednesday, a Tuesday to Monday difference of 8, and the summary "Tuesday had 20 students." Check that all three faults are reported.

## Hints

- Work out the correct answers in code first. Then compare the reply with them.
- A summary can pass every number check and still say "rising" about a falling bar. Read a few.

## Extra challenge

Draw each chart as an image. Ask a model that reads images to describe it without the table, and count how often its numbers are wrong.
