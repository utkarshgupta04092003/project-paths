# 51. Source Disagreement Report

Build a tool that answers a question from several sources and shows competing answers side by side. It helps a visitor see that notices disagree, instead of trusting one by accident.

**Time:** about 8–12 hours

Before you start, you should know how to ask a language model for named fields, group records by a value, and sort dates, including missing ones. Any local or hosted model is fine.

## What to build

- Accept sources (ID, name, date or unknown, text) and one question at a time.
- For each source that answers, ask the model for a claim: `source_id`, `value` (a time as HH:MM on a 24-hour clock, or a whole number) and `quote`. Sources that do not answer give no claim.
- Check in code that source IDs exist, each source has at most one claim, the quote appears exactly in that source, and the quote contains the number, or the hour, in digits. If a reply fails, retry once, then show the source texts with an error.
- Group claims by equal value in code. Status is `disagree` (two or more values), `agree` (one value, two or more sources), `single` (one source), or `not_covered` (no claims).
- Show each value with its source names and dates. Order groups by their newest known date, newest first. Groups with only unknown dates go last. Break ties by lowest source ID.
- Never pick a winner, by date or by vote.

## Sample sources

| ID | Name | Date | Text |
| :--- | :--- | ---: | :--- |
| S1 | Door sign | 2026-03-02 | Alder Center opens at 8:00 on weekdays. The reading room holds 20 people. |
| S2 | Website | 2026-05-10 | Alder Center opens at 9:00 on weekdays. |
| S3 | Newsletter | 2026-04-01 | On weekdays we open at 8 a.m. There is space for 20 in the reading room. |

Questions:

- Q1: When does the center open on weekdays?
- Q2: How many people fit in the reading room?
- Q3: How much does parking cost?

## Build and check

1. Ask Q1. Expect `disagree`: first 09:00 (S2, 2026-05-10), then 08:00 (S1 and S3, with their dates). "8:00" and "8 a.m." must land in one group.
2. Ask Q2 and Q3. Q2 is `agree`: 20, from S1 and S3, and S2 is not listed. Q3 is `not_covered`, with no number shown.
3. Change S2's date to unknown and ask Q1 again. Expect `disagree`: first 08:00 (newest date 2026-04-01), then 09:00 marked "date unknown". No value is called correct.
4. Feed your validator a made-up claim that cites S2 with value `08:00` and quote `opens at 8:00`, then one that cites S9. Check that both are rejected.

## Hints

- Let the model read each source. Let code decide whether sources agree.
- Sending one source at a time makes it harder for the model to mix them up.

## Extra challenge

Let a reviewer mark one source as trusted for a question. Show that choice beside the result without hiding the other values.
