# 22. Grid Robot Policy Lab

Teach a tiny simulated cleaning robot to pick a short route.

**Time:** about 16–23 hours

Before you start, you should know arrays and max operations.

## What to build

- Use synchronous value iteration with deterministic moves, invalid moves staying in place, discount .5 and rewards on transitions.
- Terminal values stay zero.
- Break policy ties by a documented direction order.

## Sample fixture

Line cells A—B—G with G terminal. Move left or right. Reward +4 on entering G and -1 on other moves. Initialize all values to 0.

## Build and check

1. After sweep 1 report A=-1, B=4, G=0.
2. After sweep 2 report A=1, B=4, G=0.
3. After sweep 3 report unchanged values and a right move from both A and B.
4. Follow the greedy policy from A and reach G in two moves with discounted return 1.

## Hints

- Use a separate array for the next sweep.

## Extra challenge

Add a longer branch and change rewards to compare policies.
