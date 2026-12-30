# 13. Toy Resolver Cache

Implement a caching resolver for a local, structured name-record fixture.

**Time:** about 10–15 hours

Before you start, you should know maps and timers.

## What to build

- Use lower-case names and remove an optional trailing dot.
- Keep expiry at lookup time plus supplied TTL.
- Cache misses for two seconds.
- Call only the in-process fixture source.

## Sample fixture

Fixture returns oak.test=A:192.0.2.10 with 5-second TTL until second 5, when it returns 192.0.2.11. missing.test always returns absent. Count fixture calls.

## Build and check

1. At t=0 look up Oak.Test. and see original result, one source call.
2. At t=4 look up oak.test and see same value with no additional call.
3. At t=5 look up again and see 192.0.2.11 with total two calls.
4. Look up missing.test at 5,6,7 and see exactly two source calls for that name.

## Hints

- Make normalization and expiration independent of how records are retrieved.

## Extra challenge

Handle aliases with loop detection and distinct lifetimes.
