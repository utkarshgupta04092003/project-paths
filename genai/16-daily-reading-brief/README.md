# 16. Daily Reading Brief

Build a tool that turns several campus articles into a short brief, groups repeated news, and links every claim to its source. It helps busy students see what is new and where sources disagree.

**Time:** about 7–10 hours

Before you start, you should know how to ask a language model for nested records (lists inside lists), check that a quote appears in a text, and convert "2 p.m." to 14:00. Any local or hosted model is fine.

## What to build

- Accept articles with unique IDs. Reject a repeated ID. With no articles, show "Nothing to read" without calling the model.
- Ask for `items`, each with `summary` (at most 25 words, no clock times), `sources` (`article_id` and `quote`), and `times`. Each time has `article_id`, `kind` (`starts` or `closes`), `value` (24-hour `HH:MM`), and `quote`.
- Every article must support an item. Each quote must appear exactly in its article. A time quote must contain that time, and its article must be a source of the item.
- If one item has different values of the same kind, mark "Sources disagree" and show every value with its source. Never pick one.
- Code prints times and source links. Order items by their lowest article ID.
- Retry a bad reply once, then show article titles with an error. Keep the last good brief after a restart.

## Sample articles

| ID | Title | Text |
| :--- | :--- | :--- |
| A1 | Library hours | The Maple Campus library stays open until 10 p.m. during exam week, from March 9. |
| A2 | Exam week | Study late: library doors close at 10 p.m. in exam week, starting March 9. |
| A3 | New workshop | A citation workshop runs March 11 in Room 14. It starts at 2 p.m. |
| A4 | Workshop notice | The March 11 citation workshop in Room 14 starts at 3 p.m. |
| A5 | Café news | The campus café has added vegetable soup to its menu. |

## Build and check

1. Brief A1–A3. Expect two items: library hours, sourced to A1 and A2, closing 22:00; and the workshop, sourced to A3, starting 14:00.
2. Open each source link. Check that the quoted words appear there and that each summary adds nothing new.
3. Add A4 and run again. The workshop item cites A3 and A4, shows 14:00 and 15:00, and is marked "Sources disagree". The library item has no mark.
4. Add A5 and run again. Expect a third item with no time. Then feed your validator a made-up reply that quotes A1 as saying "until 11 p.m.". Check that it is rejected.

## Hints

- Two articles about one event belong together even when they disagree.
- A matching quote shows where words came from, not that the summary is fair. Read both.

## Extra challenge

Split summaries into sentences and let readers select one to highlight the quotes that support it.
