# 12. Leakage in Patient Splits

Build a checker that finds hidden cheating in a model that predicts missed appointments. It helps a made-up clinic avoid trusting a score that will not hold in real use.

**Time:** about 8–12 hours

Before you start, you should know how to group rows, work with dates as day numbers, and measure accuracy (share of correct predictions).

Leakage means the model gets information during testing that it would not have in real use.

## What to build

- Read visits with `visit`, `patient`, `booked` (day the appointment was made), `day` (day it happens) and `missed` (0 or 1). Reject repeated visit IDs and `booked` after `day`.
- Audit a split (which visits train and which test). List every patient who has visits on both sides.
- Read a list of column names (names only; the models below do not use their values) and check each against the catalogue below. The user picks the prediction point: `booking` or `day before`. Reject columns known only later, the target `missed`, and names not in the catalogue.
- Calculate `prior_missed`: the patient's missed visits with a day strictly before the cutoff. The cutoff is `booked` at booking, or `day − 1` for day before.
- Build a `memory` model: predict the commoner label among that patient's training visits. For a new patient, use the commoner label in all training visits. Ties predict 0.
- Compare with a baseline that always predicts the commoner training label.
- Refuse to train if any patient crosses or any column is rejected.
- Offer an "audit only" mode that scores a bad split anyway and marks the result `LEAKY`.

| Column | Known at |
| :--- | ---: |
| age, lead_days, prior_missed | booking |
| reminder_reply | day before |
| check_in_minutes | appointment start |
| note_length, lifetime_missed | after the visit |

## Sample data

| Visit | Patient | Booked | Day | Missed |
| :--- | ---: | ---: | ---: | ---: |
| V01 | P1 | 1 | 4 | 1 |
| V02 | P1 | 2 | 11 | 1 |
| V03 | P2 | 1 | 5 | 0 |
| V04 | P2 | 5 | 12 | 0 |
| V05 | P3 | 2 | 6 | 1 |
| V06 | P3 | 6 | 13 | 1 |
| V07 | P4 | 3 | 7 | 0 |
| V08 | P4 | 7 | 14 | 0 |
| V09 | P1 | 11 | 18 | 1 |
| V10 | P1 | 20 | 25 | 0 |
| V11 | P2 | 6 | 19 | 0 |
| V12 | P2 | 19 | 26 | 0 |
| V13 | P5 | 4 | 8 | 0 |
| V14 | P5 | 8 | 15 | 0 |
| V15 | P6 | 5 | 9 | 1 |
| V16 | P6 | 9 | 16 | 1 |

**Row split:** odd visit numbers train, even numbers test. **Patient split:** all visits of P3 and P4 test; the rest train.

Candidate columns: `age`, `lead_days`, `prior_missed`, `reminder_reply`, `check_in_minutes`, `note_length`, `lifetime_missed`, `missed`.

## Build and check

1. Audit the row split: all six patients, P1 to P6, cross. In audit-only mode the memory model scores 7/8 and the baseline 5/8. Both are marked `LEAKY`.
2. Audit the patient split: nobody crosses, with 12 training and 4 test visits. Memory scores 2/4 and the baseline 2/4. The high score came from seeing the same people.
3. At `booking`, allow `age`, `lead_days` and `prior_missed`, and reject the other five. At `day before`, `reminder_reply` is also allowed. Add `shoe_size`: it is rejected as unknown.
4. Show `prior_missed` for V02, V09 and V10. At booking: 0, 1, 3. Day before: 1, 2, 3. `lifetime_missed` would be 3 for all, because it looks into the future. Training with the full column list is refused; with the three booking columns and the patient split it proceeds.

## Hints

- Keep the catalogue as data, not as `if` statements.
- Note that V02's day equals V09's booking day.

## Extra challenge

Add a time rule too: every test visit must happen after every training visit. Design a split that satisfies both rules.
