# 41. RAG Failure Explorer

Build a tool that shows why a help answer went wrong: the text was missing, search did not find it, or the model misused it. It helps a support team fix the right part.

**Time:** about 8–12 hours

Before you start, you should know how to search a few documents and get named fields from a language model. This is RAG (retrieval-augmented generation): search, then answer from what was found. Any local or hosted model is fine.

## What to build

- Search the articles, pass the top two to the model, and show their IDs beside the expected article.
- Ask for `value` (number or null), `source_id` (article ID or null), `not_covered` (true or false) and a short `sentence`.
- Require a passed `source_id` or null. If `not_covered` is true, both `value` and `source_id` are null; otherwise neither is. Retry once, then save `invalid_reply`.
- Label each valid run with the first rule that fits:
  1. No expected article: `pass` if `not_covered`, else `unsupported_answer`.
  2. Expected article not in the collection: `missing_source`.
  3. Expected article not passed to the model: `search_failure`.
  4. Wrong `value` or `source_id`: `answer_failure`.
  5. Otherwise: `pass`.
- Let the user choose the passed articles, to cause failures on purpose.
- Save every run. Running again adds another.

## Sample articles and cases

| ID | Article text |
| :--- | :--- |
| A1 | A password reset link expires after 30 minutes. |
| A2 | Library books are lent for 14 days. |
| A3 | Each student gets 200 free printed pages per term. |
| A4 | A locker costs 5 campus tokens per term. |
| A5 | A guest Wi-Fi pass lasts 24 hours. |

| Case | Question | Expected article | Expected value |
| :--- | :--- | ---: | ---: |
| Q1 | How long does a reset link work, in minutes? | A1 | 30 |
| Q2 | How many days can I keep a library book? | A2 | 14 |
| Q3 | How many free pages can I print each term? | A3 | 200 |
| Q4 | How many tokens is a locker per term? | A4 | 5 |
| Q5 | How many hours does a guest Wi-Fi pass last? | A5 | 24 |
| Q6 | How many tokens is the gym fee? | none | null |

Recorded runs. A null `value` means `not_covered` is true.

| Run | Case | Passed | `value` | `source_id` |
| :--- | ---: | ---: | ---: | ---: |
| R1 | Q1 | A1 | 30 | A1 |
| R2 | Q2 | A3 | null | null |
| R3 | Q3 | A3 | 20 | A3 |
| R4 | Q4 | A4 | 5 | A4 |
| R5 | Q5, with A5 removed | A1 | null | null |
| R6 | Q6 | A4 | 10 | A4 |

## Build and check

1. Write the labeller and load R1–R6. Expect, in order: `pass`, `search_failure`, `answer_failure`, `pass`, `missing_source`, `unsupported_answer`. The totals are 2 passes and 1 of each other label.
2. Feed the validator a made-up reply for Q4 that was passed only A4 but cites A2. Check that it is rejected.
3. Connect search and the model, then run Q1–Q6. Q6 passes only if the reply says `not_covered`.
4. Pass Q2 only A3 and expect `search_failure`. Remove A5, run Q5 and expect `missing_source`. Restore A5. Restart and check that saved runs keep their labels.

## Hints

- Decide the label in code. Do not ask the model why it failed.
- A lucky correct value without the right article is still a search failure.

## Extra challenge

Compare failure counts when search passes one article or three.
