# 25. Prediction Breakdown Report

Build a tool that splits one prediction into the part caused by each input, so the parts add up exactly. It helps a made-up bicycle workshop explain its time estimates to customers.

**Time:** about 9–12 hours

Before you start, you should know averages, loops and how to list every order of a few items.

## What to build

- The model is `minutes = 20 + 5×age + 10×parts + 15×rust + 6×age×rust`. Age and parts are whole numbers of 0 or more; rust is 0 or 1. Reject anything else.
- The background set is a list of past jobs. The baseline is the model's average prediction over it.
- To value a set of known inputs, take each background row, replace those inputs with the job's values, predict, and average. Keep each background row's other values together.
- For each of the 6 orders of the inputs, start with none known and add one at a time. Record how much the value changes. An input's contribution is its average change over all orders. This is called the Shapley value.
- The report shows baseline, contributions and prediction. Sort by contribution size, ignoring sign; ties follow age, parts, rust.
- The explaining code may only ask the model for predictions. It must not read the formula.
- Say that this explains the model, not the real cause of long repairs.

## Sample data

Background jobs:

| Job | Age | Parts | Rust |
| :--- | ---: | ---: | ---: |
| B1 | 1 | 1 | 0 |
| B2 | 2 | 3 | 0 |
| B3 | 3 | 2 | 0 |
| B4 | 4 | 2 | 0 |
| B5 | 3 | 1 | 1 |
| B6 | 5 | 3 | 1 |
| B7 | 6 | 2 | 1 |
| B8 | 8 | 2 | 1 |

Jobs to explain, as (age, parts, rust): J1 (8, 2, 1), J2 (8, 2, 0), J3 (0, 2, 1), J4 (4, 2, 0), J5 (4, 5, 1).

## Build and check

Results must be within 0.000001.

1. The baseline is 84. Predictions for J1 to J5 are 143, 80, 55, 60 and 129.
2. J1 is age +35.75, rust +23.25, parts 0. A simpler method, changing one input at a time from nothing known, gives only 84 + 27.5 + 15 = 126.5. Show both.
3. Contributions as (age, parts, rust): J2 (23.75, 0, −27.75), J3 (−40.25, 0, 11.25), J4 (−2.25, 0, −21.75), J5 (−2.25, 30, 17.25). Each row plus 84 equals its prediction. J5 lists parts, rust, age.
4. Explain all eight background jobs: each input's contributions average 0. Save a text report for J1, and reject a job with rust 2.

## Hints

- Write one `value(job, known_inputs)` function first.
- Why is J4's age contribution not zero, though its age is the average?
- An input that the model ignores should get exactly 0. Add one to test this.

## Extra challenge

Handle any number of inputs by sampling random orders with a fixed seed. Measure how close 100 orders come to the exact answer.
