# 31. Small Student Model

Build a tiny model that learns by copying the probabilities of a bigger one. It helps a made-up pet shelter run an animal guesser on a very weak computer. This is called distillation; the bigger model is the teacher, the small one the student.

**Time:** about 9–13 hours

Before you start, you should know probabilities, logarithms and gradient steps (small changes that reduce a loss).

## What to build

- The teacher's answers are given: percentages for cat, dog, fox. Reject negative values or totals other than 100.
- The student sees only one input, either size or ears, and stores three probabilities for each of its values.
- The best soft student stores the average teacher probabilities of matching rows. A hard student instead stores how often each class was the teacher's top choice.
- Distance to the teacher is the average over rows of the summed squared probability differences. Choose the input whose soft student has the smaller distance.
- Also learn the soft student by gradient steps: keep three scores per input value, turn them into probabilities with softmax (`e^score / sum`), and reduce cross-entropy (`−sum of teacher × ln student`), averaged over the rows with that value. Use rate 1 for 1,000 steps.
- Temperature `T` softens the teacher: raise each probability to `1/T`, then divide by their total.
- Test on true labels with accuracy (ties go cat, dog, fox) and log loss (average `−ln` of the true class's probability; `infinity` if zero).

## Sample data

Each teacher row is cat/dog/fox.

| Size and ears | Row 1 | Row 2 | Row 3 |
| :--- | ---: | ---: | ---: |
| small, pointed | 80/10/10 | 60/10/30 | 70/10/20 |
| small, round | 50/40/10 | 60/30/10 | 40/50/10 |
| large, pointed | 20/50/30 | 10/60/30 | 30/40/30 |
| large, round | 10/80/10 | 10/90/0 | 10/70/20 |

Test set: five small animals (cat, cat, cat, dog, fox) and three large (dog, dog, fox).

## Build and check

1. Distance is 0.0483 for size and 0.1058 for ears, so choose size.
2. The soft student stores small = 0.60/0.25/0.15 and large = 0.15/0.65/0.20. The hard student stores small = 0.833/0.167/0 and large = 0/1/0. Its distance is 0.1828.
3. Gradient training from zero scores reaches the soft values within 0.001. Both students score 5/8. Soft log loss is 0.911; hard is `infinity`.
4. At `T = 2`, the row 80/10/10 becomes 0.586/0.207/0.207, and 10/90/0 becomes 0.25/0.75/0. At `T = 1` rows are unchanged. Save the soft student, restart and repeat step 3's test.

## Hints

- The student must never see the test labels.
- Print the student's six numbers often.
- What does a zero probability claim about the future?

## Extra challenge

Train on the softened targets at `T = 2` and report how test log loss changes.
