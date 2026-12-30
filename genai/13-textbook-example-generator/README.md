# 13. Textbook Example Generator

Build a tool that writes new two-digit addition word problems and checks every answer in code. It helps teachers make practice sheets without checking each sum by hand.

**Time:** about 6–9 hours

Before you start, you should know how to ask a language model for a list of records, check numbers in code, and find the ones digit of a number. Any local or hosted model is fine.

## What to build

- Let a teacher ask for 1–10 questions, with carrying, without carrying, or either. "Carrying" means the two ones digits add to 10 or more.
- Ask for `examples`, each with `a`, `b`, `answer`, and `story` (at most 25 words).
- Accept an example only if `a` and `b` are whole numbers from 10 to 99, `answer` equals `a + b`, and the carrying choice is met. The story's digit numbers must be `a` and `b`, with no others.
- Reject a pair already used in the lesson or the sheet. Order does not matter: 47 + 32 repeats 32 + 47.
- Keep accepted examples. Ask once more for only the missing number. If still short, show what passed and how many are missing.
- Refuse a count outside 1–10, or any operation except addition, before calling the model.

## Sample lesson

| Lesson example | Answer |
| :--- | ---: |
| 32 + 47 | 79 |
| 58 + 26 | 84 |
| 61 + 39 | 100 |

Made-up first reply for a request of five, with "either". Unless shown, each story reads "Sam has `a` shells and finds `b` more."

| Item | a | b | answer |
| :--- | ---: | ---: | ---: |
| X1 | 24 | 35 | 59 |
| X2 | 47 | 32 | 79 |
| X3 | 45 | 38 | 73 |
| X4 | 7 | 50 | 57 |
| X5 | 29 | 64 | 93 |

## Build and check

1. Ask your model for five questions. Check that each accepted one follows every rule, and that the answer shown is the one your code calculated.
2. Load the made-up reply. X1 and X5 pass. X2 repeats a lesson pair, X3 should be 83, and X4 is out of range. The tool must ask for exactly three more.
3. Start a new sheet with "with carrying". Feed X1 and X5. Reject X1 (4 + 5 = 9) and accept X5 (9 + 4 = 13). Then feed 99 + 99 = 198 and check that it passes.
4. Start a new sheet. Feed 24 + 35 = 59 with the story "Mia has 24 shells and finds 35 more on day 2." Reject it for the extra number. Request a subtraction sheet and check that no model call is made.

## Hints

- Treat the model's `answer` as a claim to test, not a fact.
- Sort each pair before comparing it with earlier pairs.

## Extra challenge

Add subtraction, and let teachers choose whether negative answers are allowed.
