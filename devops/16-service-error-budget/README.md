# 16. Service Error Budget

Decide whether a service can keep shipping after a scripted incident.

**Time:** about 11–15 hours

Before you start, you should know counters and ratios.

## What to build

- Use an SLO of 99% successful requests.
- Weight by request count.
- Define burn as observed failure rate divided by 1%.
- Hold a release when the window exceeds its allowed failure count.

## Sample fixture

Three periods each with 1000 requests and respectively 5, 35 and 0 failures. Then append a fourth period of 1000 requests and zero failures. Use cumulative windows from the first period.

## Build and check

1. Calculate 0.5× burn for period 1.
2. Calculate 2× burn across periods 1 and 2 from 40 failures in 2000 requests.
3. At 3000 requests, compare 40 failures against 30 allowed and hold releases.
4. At 4000 requests, equality with 40 allowed permits release under the stated rule.

## Hints

- Track failures and requests, and derive rates at query time.

## Extra challenge

Compare a rolling window with cumulative reporting.
