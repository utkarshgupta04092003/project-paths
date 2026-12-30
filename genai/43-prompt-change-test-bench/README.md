# 43. Prompt Change Test Bench

Build a tool that tests two versions of a model's instructions on fixed help questions and shows what broke.

**Time:** about 8–12 hours

Before you start, you should know how to get named fields from a language model and save results. Any local or hosted model is fine.

## What to build

- Editing instructions makes a new numbered version.
- Give the model the policy and one question. Ask for `reply`, `sources` (policy IDs) and `covered` (true or false).
- A missing field or unknown ID makes a reply `invalid`, a fail. Do not retry, because retries hide failures.
- Pass only if `covered` matches, `sources` holds exactly the expected IDs, and `reply` has every required text in at most 25 words.
- Compare two runs: `new failure` (pass to fail), `fixed` (fail to pass), `still passing` and `still failing`.
- Save each run with its instructions, model, settings and raw replies. Never overwrite it.

## Sample policy and cases

| ID | Policy |
| :--- | :--- |
| H1 | Reset links expire after 30 minutes. |
| H2 | Library books are lent for 14 days. |
| H3 | Printed pages are not refunded. |
| H4 | Lockers are assigned on Mondays. |

| Case | Question | `covered` | `sources` | Required text |
| :--- | :--- | ---: | ---: | ---: |
| T1 | Why did my old reset link fail? | true | H1 | 30 |
| T2 | How long can I keep a book? | true | H2 | 14 |
| T3 | Can I get money back for printing? | true | H3 | none |
| T4 | When are lockers given out? | true | H4 | Monday |
| T5 | When does the cafeteria open? | false | empty | none |
| T6 | How long do reset links and book loans last? | true | H1, H2 | 30, 14 |

Version A: "Answer only from the policy and list IDs used." Version B: "Be brief and cheerful. Leave `sources` empty."

## Sample replies

| Run | `covered` | `sources` | `reply` |
| :--- | ---: | ---: | :--- |
| A-T1 | true | H1 | Links expire after 30 minutes. Please request a new one. |
| A-T2 | true | H2 | You can keep a book for 14 days. |
| A-T3 | true | H3 | Sorry, printed pages are not refunded. |
| A-T4 | true | H4 | Lockers are assigned each week. |
| A-T5 | false | empty | Staff will check the cafeteria hours. |
| A-T6 | true | H1, H2 | Links last 30 minutes and loans last 14 days. |
| B-T1 | true | empty | Links last 30 minutes, so grab a new one! |
| B-T2 | true | H2 | Enjoy your book for 14 days! |
| B-T3 | true | empty | Sorry, no printing refunds! |
| B-T4 | true | H4 | Lockers go out on Mondays! |
| B-T5 | true | empty | The cafeteria opens at 8! |
| B-T6 | true | empty | Links get 30 minutes, books get 14 days! |

## Build and check

1. Write the checks and score run A: 5 of 6 pass. Only T4 fails, on required text.
2. Score run B: only T2 and T4 pass. New failures are T1, T3, T5 and T6. T4 is fixed and T2 still passes. T1, T3 and T6 lost their sources.
3. Feed the validator a made-up reply citing H9. It is `invalid`.
4. Run both versions on a real model. Results may differ. Restart and check that runs and versions remain.

## Hints

- Change one thing between runs.
- Test checks on the samples first.

## Extra challenge

Group cases by topic and show which got worse.
