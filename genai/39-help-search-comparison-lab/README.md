# 39. Help Search Comparison Lab

Build a lab that compares keyword search, meaning-based search, and both combined, to show a help-center team what each misses.

**Time:** about 9–12 hours

Before you start, you should know how to rank and score lists. Meaning-based search uses an embedding model (it turns text into comparable numbers), local or hosted.

## What to build

- Return up to 3 article IDs per method. Choose a keyword scoring rule and return nothing when no word scores. Break ties by smaller ID.
- Combine two lists: rank 1 earns 3 points, rank 2 earns 2, rank 3 earns 1. Add them and take the top 3.
- Report `found in top 3` and `found first` per method, with each miss. Keep questions with no target separate.
- Also score saved lists without any model.
- Reject unknown or repeated IDs, over 3 results, and vectors of unequal length. Do not search a blank question. If embedding fails, mark the run incomplete.

## Sample articles

| ID | Text |
| :--- | :--- |
| H1 | Reset your password: use the Forgot password link. |
| H2 | Change your email: open Account settings. |
| H3 | Borrowing time: keep an item for 14 days. |
| H4 | Renew a loan: select Renew before the due date. |
| H5 | Book a study room: pick a free hour. |
| H6 | Cancel a booking: open My bookings. |
| H7 | Print a file: collect it at the desk printer. |
| H8 | Damaged items: tell the help desk. |

## Questions and saved results

| Question | Target | Keyword | Meaning |
| :--- | ---: | ---: | ---: |
| 1. I forgot my password. | H1 | H1 H2 H6 | H1 H2 H4 |
| 2. I cannot get into my account. | H1 | H2 H6 H3 | H2 H1 H6 |
| 3. How do I change my email? | H2 | H2 H1 H7 | H2 H1 H8 |
| 4. How long can I keep a book? | H3 | H3 H4 H5 | H4 H5 H8 |
| 5. Can I renew my loan? | H4 | H4 H3 H6 | H4 H3 H5 |
| 6. How do I book a study room? | H5 | H5 H6 H4 | H5 H6 H3 |
| 7. I no longer need my reserved room. | H6 | H5 H3 H8 | H6 H5 H4 |
| 8. How do I print a file? | H7 | H7 H2 H1 | H7 H8 H2 |
| 9. The DVD I borrowed is cracked. | H8 | H3 H4 H2 | H5 H7 H8 |
| 10. Where do my new contact details go? | H2 | H7 H3 | H2 H1 H5 |
| 11. Is the cafe open Sunday? | none | (empty) | H5 H3 H7 |

## Build and check

1. Score the saved lists for questions 1–10. Keyword: 6 in top 3, 6 first. Meaning: 9 in top 3, 7 first.
2. Combine them: 9 in top 3, 6 first. Against keyword, it gains questions 2, 7, and 10. Against meaning, it gains 4 and loses 9.
3. Check question 11 is outside the scores, with combined H5 H3 H7. Feed the validator `H1 H1`, `H9`, and a four-ID list. All are rejected.
4. Run all eleven live. Record lists and scores, which may differ from the saved ones, and explain each miss.

## Hints

- Save article vectors once per embedding model.
- Meaning search often returns something even when nothing fits.

## Extra challenge

Give each method's top 3 to one answer model and compare the answers.
