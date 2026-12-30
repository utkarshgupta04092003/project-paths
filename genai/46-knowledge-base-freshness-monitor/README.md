# 46. Knowledge Base Freshness Monitor

Build a tool that saves answers drawn from help pages and notices when a page change makes them out of date. It helps staff avoid repeating old information.

**Time:** about 10–14 hours

Before you start, you should know how to store numbered revisions of a page, find related records, and ask a language model for named fields. Any local or hosted model is fine.

## What to build

- Ask for `covered` (true or false), `value` (number or null), `page_id` and `quote`, using only current pages.
- Require a current page, a quote copied from its current text, and `value` written inside the quote. If `covered` is false, the other three are null. Retry once, then save no answer and show an error.
- Save each answer with its question, page revision and status: `current`, `stale` or `needs_review`. Never delete old answers.
- A new revision makes `current` answers from that page `stale`, then asks their questions again. Identical text creates no revision.
- Removing a page makes its `current` answers `needs_review`. Do not ask again automatically.
- Adding a new page makes `current` not-covered answers `stale` and asks those questions again.
- If asking again fails, the question has no current answer. Offer a retry. Keep everything after a restart.

## Sample pages

| Page | Text |
| :--- | :--- |
| parking, revision 1 | The student car park opens at 8 a.m. on weekdays. |
| parking, revision 2 | The student car park opens at 9 a.m. on weekdays. |
| bikes, revision 1 | The bike shelter holds 40 bikes. |
| bikes, revision 2 | The bike shelter holds 50 bikes. |
| permits, revision 1 | A student parking permit costs 2 tokens per term. |

Questions: Q1 "At what hour does the car park open?" Q2 "How many bikes fit in the shelter?" Q3 "How many tokens does a parking permit cost?"

## Build and check

1. Add parking and bikes, revision 1 of each. Ask Q1–Q3. Expect 8, 40 and not covered. All three are `current`.
2. Publish parking revision 2. The answer 8 becomes `stale` and a new answer 9 cites revision 2. There are 3 current and 1 stale. Publish the same text again and check that nothing changes. Then feed the validator a made-up Q1 reply with value 8 and quote "opens at 8 a.m." It is rejected.
3. Add the permits page. The not-covered answer becomes `stale` and Q3 now answers 2. Then remove the parking page. The answer 9 becomes `needs_review`. Totals are 2 current, 2 stale and 1 needs review.
4. Make the model unreachable, for example with a wrong address, and publish bikes revision 2. The answer 40 becomes `stale` and Q2 has no current answer. Restore the model and retry. Expect 50. Restart and check for 2 current, 3 stale and 1 needs review.

## Hints

- Save the revision number with the answer at the moment you create it.
- Mark old answers stale before calling the model, so a failed call cannot leave them looking fresh.

## Extra challenge

Show, for each stale answer, the old and new page text with the changed words marked.
