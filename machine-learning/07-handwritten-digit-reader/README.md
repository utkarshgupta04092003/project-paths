# 07. Handwritten Digit Reader

Build a program that reads a small picture of a handwritten digit. It helps you see how a neural network (layers of adjustable weighted sums) learns from examples.

**Time:** about 16–22 hours

Before you start, you should know arrays and matrix multiplication, what a slope (derivative) means, and how to load binary or image files.

## What to build

- A baseline that averages the training pictures of each digit and picks the average with the smallest squared pixel distance. Ties go to the smaller digit.
- A network with 784 inputs, one hidden layer, and 10 outputs. Softmax turns outputs into probabilities: `e^score / sum of all e^score`.
- Write the forward pass, loss (`−ln` of the true digit's probability), and backpropagation (passing the error back to adjust weights) yourself.
- Scale pixels from 0–255 to 0–1. Reject a picture of the wrong size.
- Choose settings using validation data only. Use the test data once, at the end.
- Save the weights and settings. A reload must give identical predictions.
- Report accuracy and a 10 × 10 table of true digit against predicted digit.

## Sample data

Small check pictures are 3 wide by 5 tall. `#` is 1 and `.` is 0; `/` separates rows.

| Picture | Rows |
| :--- | ---: |
| Average of 0 | `###/#.#/#.#/#.#/###` |
| Average of 1 | `.#./##./.#./.#./###` |
| Average of 7 | `###/..#/..#/..#/..#` |
| A | `#.#/#.#/#.#/#.#/###` |
| B | `###/..#/..#/..#/###` |
| C | `.#./##./#../#.#/###` |

For real training, download the public MNIST set of 28 × 28 digit pictures: 60,000 for training and 10,000 for testing. Train on the first 50,000 and keep the last 10,000 for validation.

## Build and check

1. Run the baseline on A, B and C. Expect 0, 7 and 0. C is 5 pixels away from both 0 and 1.
2. Give softmax the scores 2, 1, 0: expect 0.665, 0.245, 0.090. If the first is true, loss is 0.408. With all scores equal across ten digits, loss is 2.303.
3. Check a few backpropagation slopes by nudging one weight up and down and measuring the loss; they should closely agree. Then train on 100 pictures until all 100 are correct.
4. On MNIST test data, expect the baseline, fitted on your 50,000, to score 80–84% and your network at least 95%. Always guessing 1 scores 11.35%. The table's cells must total 10,000. Reload and confirm the same score.

## Hints

- Print array shapes at every layer.
- Start with random small weights and small batches.
- If loss grows, try a smaller learning rate (step size).

## Extra challenge

Let a user draw a digit, centre it in a 28 × 28 picture, and show the three likeliest answers.
