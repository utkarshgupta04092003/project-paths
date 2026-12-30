# 60. End-to-End Knowledge Assistant Lab

Build a library assistant with versioned search, cited answers, a review queue, and release checks. It helps staff publish new rules without quietly breaking answers.

**Time:** about 20–28 hours

Before you start, you should know how to index and search passages, validate model replies, store versions, and build a simple review screen. Any local or hosted model is fine.

## What to build

- Keep each version and its search index separate. Only one is active. Users may also choose an older published version.
- Ask for `status` (`answered` or `not_covered`), `value` (number or null), `passage_id`, and `quote`.
- Check that an answered reply cites an exact quote from the chosen version containing the value. A `not_covered` reply has null value, passage, and quote. A failed check creates a review item and fails that question.
- An evaluation run scores status, value, and passage against expected labels. Reviewers can close items, but cannot change that run's score.
- Publish a candidate only if its latest run passes at least 18 of 20, passes Q1, Q8, and Q19, and has no open review items.
- A failed release leaves the active version unchanged. Publishing again changes nothing. A restart keeps versions, runs, and reviews.

## Sample knowledge base

Each row becomes: `{service}: borrow for {days} days. Late fee {fee} tokens per day.`

| Passage and service | Days | Fee |
| :--- | ---: | ---: |
| P1 Books | 21 | 1 |
| P2 Films | 7 | 3 |
| P3 Board games | 14 | 2 |
| P4 Laptops | 3 | 10 |
| P5 Cameras | 5 | 8 |
| P6 Sheet music | 28 | 1 |
| P7 E-readers | 14 | 4 |
| P8 Tool kits | 7 | 5 |
| P9 Magazines | 10 | 1 |

This is v1. Version v2 changes book days to 28 and laptop fee to 12.

For P1 to P9 in order, ask "How many days can I borrow {service}?" then "What is the late fee for {service}?" These are Q1 to Q18. Q19 asks Sunday opening hours and Q20 asks about online renewal; both are `not_covered`.

## Build and check

Use a fake model with saved replies for repeatable checks. Replies are correct unless stated.

1. Publish v1 after a 20/20 run. Q1 gives 21 and Q8 gives 10.
2. Run a v2 candidate with P4 removed. Q7 and Q8 become `not_covered`. It scores 18/20, but Q8 blocks release. v1 stays active.
3. Restore P4 and run again. Replay: Q6 gives 14 quoting P3's "borrow for 14 days"; Q14 cites P7 with quote "fee 4 coins"; Q20 gives 9 without evidence. Expect 17/20, two review items (Q14, Q20), and a block. Close both; it stays blocked.
4. Run again with only Q6 wrong. Expect 19/20, no review items, and a successful release. v2 gives Q1 28 and Q8 12; choosing v1 still gives 21 and 10. Finally, try your real model and report its failures.

## Hints

- Record data version, search settings, model, and instruction with every run.
- A real quote can support the wrong field. Expected labels catch what quote checks miss.

## Extra challenge

Report search misses and answer errors separately.
