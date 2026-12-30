# 56. Multi-Step Research Notebook

Build a notebook that splits a big question into smaller ones, searches supplied guides, and keeps evidence for each answer. It helps a family plan a visit and see what is still unknown.

**Time:** about 12–16 hours

Before you start, you should know how to chain model calls, search a few documents, and save structured records. Any local or hosted model is fine.

## What to build

- Take one question. Ask for 2 to 5 subquestions, each with a unique ID, text, and `topic` (`hours`, `entry`, or `classes`).
- For each, search the guides, then ask for `status` (`answered` or `unknown`), `answer`, `value` (text or number, or null), `guide_id`, and `quote`.
- Check that an answered part cites a supplied guide and an exact quote from it. A time or number in `value` must appear in the quote. An unknown part has null `value`, guide, and quote.
- Build the final brief in code from the saved parts, in subquestion order. Label every unknown part. A reader can open any part to see its evidence.
- Retry a failed reply once. If it still fails, mark only that part `unknown` with an error. Refuse a blank question.
- Reopening a saved notebook shows the same results without model calls. When guides change, mark it `out of date` until rerun.

## Sample guides

| ID | Title | Text |
| :--- | :--- | :--- |
| G1 | Fern Hill hours | Open Tuesday to Sunday, 9:00 to 17:00. Closed Monday. Last entry is 16:30. |
| G2 | Entry rules | Adults pay 6 tokens. Children under 12 enter free with an adult. Dogs are not allowed. |
| G3 | Classes | Seed planting class: Saturdays at 10:00. There are 8 places. Each place costs 4 tokens, plus entry. |

Question: "When is the Saturday seed planting class, what is the total entry price for one adult and one 9-year-old, and can we bring our dog?"

## Build and check

1. Split the question. Expect at least three parts covering class time (`classes`), entry price (`entry`), and the dog (`entry`). Check that IDs are unique.
2. Answer them. Expect class value 10:00 from G3, entry value 6 from G2, and a clear "no" for the dog from G2. The brief must not use the 9:00 opening time as the class time.
3. Open each part and check its quote. Restart the app and reopen the notebook. Expect the same brief and no model calls.
4. Remove G3 and rerun. Class time is `unknown`; entry and dog stay answered. Then feed your validator a made-up entry reply that cites G1 with quote `Adults pay 6 tokens`. Check that it is rejected.

## Hints

- Save each subquestion, its search results, and its answer before moving on.
- A related fact is not an answer. Opening hours do not give a class time.

## Extra challenge

Let the reader edit one subquestion and rerun only that part.
