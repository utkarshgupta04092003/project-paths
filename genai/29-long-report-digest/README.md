# 29. Long Report Digest

Build a tool that summarizes a long report section by section, then combines the results. It helps busy committee members without losing key facts or hiding contradictions.

**Time:** about 8–12 hours

Before you start, you should know how to split text into sections, run a language model over several inputs, and check named fields. Any local or hosted model is fine.

## What to build

- Stage 1: send one section at a time. Ask for `facts`, each with a `name`, `value`, and `quote`. Allowed names are `opening_date`, `meals_served`, `volunteers`, `money_spent`, `next_goal`, and `visitors`.
- Check that each quote appears in that section and each value is copied from its quote. Your code adds a fact ID and section ID.
- Stage 2: send only the facts. Ask for `sentences`, each with `text` and `fact_ids`, at most 100 words in total.
- Check that IDs exist, every fact is cited, and each number written with digits occurs in a cited value. When one name has different values, one sentence must cite and state both.
- List names with no fact as `not stated`, and name skipped blank sections.
- If a reply fails a check, retry once. A failed section is marked missing and the digest is labelled incomplete. A failed digest shows the fact list.

## Sample report

Make four sections. In each, write this filler sentence 20 times, then the key sentences, then the filler 20 more times: "The team held its usual weekly check and found nothing new to report."

| Section | Key sentences |
| :--- | :--- |
| S1 | The Pepperfield Kitchen opened on 5 May 2025. It served 4200 meals during the year. |
| S2 | During the year, 31 volunteers helped. |
| S3 | The kitchen spent 18500 credits. |
| S4 | The final count was 4020 meals served. The next goal is to open on Sundays. |

## Build and check

1. Run stage 1. Check for six facts: the opening date and 4200 meals from S1, 31 from S2, 18500 from S3, and 4020 meals and the Sunday goal from S4.
2. Run stage 2. The digest includes the opening date and Sunday goal, and states both 4200 and 4020 as a disagreement. `visitors` is `not stated`.
3. Change 4020 to 4200 and run again. There is no disagreement. Then remove the goal sentence. There are five facts, and `next_goal` and `visitors` are `not stated`.
4. On the original report, feed your validator an S2 reply quoting S1, then a digest that never cites the goal fact. Check that both are rejected.

## Hints

- Carry facts forward as records, not only as summary text.
- Code can find differing values. Do not rely on the model to notice them.

## Extra challenge

Also summarize the whole report in one call. Compare which of the six facts each method keeps over five runs.
