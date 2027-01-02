# 30. Soft Customer Groups

Build a tool that says how strongly each customer belongs to each group, instead of forcing one choice. It helps a made-up tea shop spot customers who sit between two habits.

**Time:** about 10–14 hours

Before you start, you should know averages, variance (average squared distance from the mean), logarithms and the exponential function.

## What to build

- Fit two groups to one number per customer. Each group has a weight (its share) and a mean. Both share one variance.
- A customer's density for a group is `weight × e^(−(x − mean)² / (2 × variance))`. Membership is that density divided by the sum for both groups.
- A round computes all memberships, then updates: weight is the average membership; mean is the membership-weighted average of `x`; variance is the sum over customers and groups of `membership × (x − new mean)²`, divided by the number of customers.
- Never let variance fall below 0.01.
- The log-likelihood (how well the model explains the data) adds, over all customers, `ln(total density / sqrt(2π × variance))`. Total density is the sum for both groups. Stop when it rises by less than 0.000000001, or after 200 rounds.
- Label a customer `unsure` if the larger membership is below 0.9.
- Reject missing values. Save the fitted numbers and score new customers.

## Sample data

Weekly visits for customers C01 to C11: 1, 2, 2, 3, 3, 5, 7, 7, 8, 8, 9.

Start with weights 0.5 and 0.5, means 2 and 8, and variance 4.

## Build and check

Show four decimals.

1. In the first membership step, group 1 gets 0.9975 for score 1, 0.9890 for 2, 0.9526 for 3 and 0.5000 for 5. Scores 7, 8 and 9 mirror 3, 2 and 1. Only C06 is `unsure`.
2. After one update, weights are 0.5000, means 2.5511 and 7.4489, and variance 1.6392.
3. Train to the end. The log-likelihood never falls, by more than rounding error. C06 stays at 0.5000 each, and the means still add to 10.
4. Start both means at 5: every membership is 0.5, and after one round variance is 7.6364 and nothing ever separates. Then fit four customers who all score 4 from the first start: weights become 0.8176 and 0.1824, both means 4, and variance 0.01. Save, restart, and score 1000 without an error.

## Hints

- Finish all memberships before changing any group.
- Very small densities can round to zero. Work with their logarithms.
- Check that each customer's memberships add to 1.

## Extra challenge

Give each group its own variance, try several starts, and compare with hard grouping by nearest mean.
