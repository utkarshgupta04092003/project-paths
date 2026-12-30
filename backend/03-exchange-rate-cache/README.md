# 03. Exchange Rate Cache

Build an API that serves sample exchange rates. It should remember a rate for a short time so repeated requests skip the rate source. Use the sample rates for a learning exercise.

**Time:** about 5–8 hours

Before you start, you should know how to build a small API and read data from another service or a local test source.

## What to build

- Accept a currency pair such as USD to INR. Return the pair, its rate, and whether the result came from the source or the cache.
- A cache is a saved copy that can be reused. Keep a separate entry for each ordered pair and make it expire 60 seconds after a successful fetch.
- On a cache miss or after expiry, ask the source for the rate. Use a local source you can change and count how many times it answers.
- Reject a pair outside the supported list. If the source fails after a cache miss or expiry, return a clear service error. The next request should be able to fetch the rate again.

## Sample rates

| From | To | Rate |
| --- | --- | ---: |
| USD | INR | 80 |
| EUR | INR | 90 |
| INR | USD | 0.0125 |

## Build and check

1. Request USD to INR twice within 60 seconds. Both should return 80. The source should have been called once for that pair.
2. Request EUR to INR and INR to USD. Check that each returns its own rate and calls the source once.
3. Change USD to INR in the source to 82. Check that the cache still returns 80 at 59 seconds and that a request at 60 seconds returns 82 after fetching again.
4. Make the source fail after expiry. Check for an error. Restore it and check that the next request returns a fresh rate.

## Hints

- Think of the pair as a key and the rate plus fetch time as its saved value.
- Make time easy to control during checks, or use a shorter wait while testing.

## Extra challenge

When several requests for the same expired pair arrive together, let them share one source request.
