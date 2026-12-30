# 18. Canary Release Decision

Automate a release decision using a fixed stream of synthetic requests.

**Time:** about 12–16 hours

Before you start, you should know rollout basics and counters.

## What to build

- Keep control and canary results separate.
- Route by stable request ID modulo 10.
- Do not judge before five canary requests.
- Roll back when canary error rate is over 20%.
- Allow exactly 20%.

## Sample fixture

Use request IDs 0–49, route values with remainder 0 to canary. Control always returns success. First canary run fails only 10; second fails 10 and 30.

## Build and check

1. Route the stream: five canary requests and 45 control requests.
2. Stop the first run after ID 39: four canary samples and no decision.
3. Finish the first run: 1/5 errors, so mark it eligible for promotion.
4. Repeat with two failures: 40% and restore all routing to control.

## Hints

- Use fixture-based decisions before introducing live metrics.

## Extra challenge

Add a second decision threshold for high latency.
