# 59. Large-Scale Document Review Queue

Build a queue that reads 100 fake booking forms, accepts simple ones, and sends difficult ones to a person. It helps an office measure both workload and hidden mistakes.

**Time:** about 14–20 hours

Before you start, you should know how to create images with code, use a model that reads images, run a background worker, and keep job states. Any local or hosted model is fine.

## What to build

- Ask for `form_id`, `name`, `date` (year-month-day), and `seats`; each may be null.
- Send forms with fewer than two pages to review as `missing_page`, without a model call. Also review nulls (`unreadable`), bad dates, seats outside 1–4, wrong IDs (`invalid`), and twice-failed calls (`model_error`).
- Accept the rest automatically. Record every state change and review reason.
- Keep one record and at most one open review item per form ID, even after retries or repeated uploads.
- A claimed form unfinished after five minutes returns to the queue. Tests control the clock.
- A reviewer can correct and close an item. Keep the model's original values.

## Sample forms

For `n` from 1 to 100, ID is `F-` plus `n` as three digits, name is `Member {n}`, seats are `1 + (n mod 4)`, and date is May `1 + ((n - 1) mod 28)`, 2026.

Make 1000 × 1400 pixel pages with 40-pixel text. Page 1 has ID, name, and seats. Page 2 has the date. If `n` divides by 10, omit page 2. Otherwise, if it divides by 5, shrink both pages to 400 × 560 and cover the seats value with a black box.

For repeatable tests, a fake model returns the true values, except:

- forms with a covered value return null seats
- F-007 returns null seats
- F-012 returns seats 2
- F-033 returns date 2026-05-06
- F-041 returns seats 9

## Build and check

1. Process all forms with the fake model. Expect 78 accepted and 22 in review: 10 `missing_page`, 11 `unreadable`, 1 `invalid`.
2. Compare accepted forms whose number divides by 3 with the truth. Expect 2 wrong out of 27. Comparing all accepted forms gives 2 wrong out of 78. Report review volume separately.
3. Clear the results. Run again, stopping the worker after F-041's review item is saved but before its state changes. Restart, advance five minutes, and finish. Expect the same counts and 22 review items, not 23.
4. Upload F-012 again: no new record appears. Feed the validator a reply for F-001 with ID F-002 and check that it goes to review. Then run your real model and report its own counts and errors.

## Hints

- Save a result and its state change so that repeating the step is harmless.
- A valid-looking value can still be wrong. Only comparison with truth finds it.

## Extra challenge

Also review every form with 4 seats. Compare review volume and accepted errors under both rules.
