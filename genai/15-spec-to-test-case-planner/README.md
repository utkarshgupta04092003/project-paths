# 15. Spec to Test Case Planner

Before you start, you should know how to send a request to a language model and check its response. Use any model that can handle the sample inputs.

## What to build

Suggest expected behavior checks and point to the requirement behind each one.

## Sample setup

Use a signup spec with required email, one seat per account, and a waitlist after 20 seats.

## Build and check

1. Generate checks for a normal signup, an invalid email, and the last free seat.
2. Make sure each suggested check names the rule it covers and has an expected result.
3. Remove the rule for duplicate signup on a second device. Flag duplicate policy questions instead of inventing an answer.

## Hints

- Number the requirements so each case can point back to one.

## Extra challenge

Show the requirements with no matched case.
