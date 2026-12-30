# 13. Toy Resolver Cache

Build a resolver (a service that turns names into addresses, like DNS) that remembers answers for a while. It shows why a changed address is not seen at once.

**Time:** about 12–16 hours

Before you start, you should know maps and reading data files. No network is used.

## What to build

- `T NAME TYPE` looks up a name at second T. The test supplies T; it never goes backwards. `down` and `up` switch the source (your local record list) off and on.
- Lower-case the name and drop one trailing dot. Each dot-separated part must be 1–63 of `a-z 0-9 -`, total at most 253; else print `BADNAME calls=0`.
- A record is valid when from ≤ T < until. Asked for a name and type, the source returns the CNAME (alias for another name) if any; else all records of that type, in listed order; else `NODATA` if the name has other records; else `NXDOMAIN`.
- Cache each reply by (name, type). An entry stored at S is fresh while T < S + TTL (lifetime). `NODATA` and `NXDOMAIN` have TTL 30.
- Follow aliases with the same type. A target already visited prints `LOOP`. Follow at most 8 aliases; a ninth prints `TOOLONG`.
- While down, an expired address or alias entry may still be used if T < expiry + 60 (stale). Negative entries may not. With nothing usable, print `SERVFAIL`.
- Print `ANSWER ttl=N calls=N`: N is the smallest remaining lifetime among entries used (stale counts as 0), and calls counts queries sent, answered or not. Add ` stale` if used. `LOOP`, `TOOLONG` and `SERVFAIL` show only calls.

## Sample records

From 0 and no end unless stated.

| Name | Type | Value | TTL |
| :--- | ---: | ---: | ---: |
| oak.test (until 20) | A | 192.0.2.10 | 5 |
| oak.test (from 20) | A | 192.0.2.11 | 5 |
| www.oak.test | CNAME | oak.test | 60 |
| shop.test | CNAME | www.oak.test | 10 |
| pine.test | A | 192.0.2.20 | 100 |
| pine.test | A | 192.0.2.21 | 100 |
| a.loop.test | CNAME | b.loop.test | 60 |
| b.loop.test | CNAME | a.loop.test | 60 |
| new.test (from 40) | A | 192.0.2.30 | 10 |
| dead.test | CNAME | gone.test | 20 |
| old.test | A | 192.0.2.40 | 10 |

Also add `c1.test` to `c9.test`, each a CNAME to the next number (TTL 60), and `c10.test A 192.0.2.99` (TTL 60).

## Build and check

Run all steps in one session. Below, `.10` means `192.0.2.10`.

1. `0 Oak.Test. A`: `.10 ttl=5 calls=1`. At 4: `ttl=1 calls=0`. At 5: `ttl=5 calls=1`. `5 bad..test A`: `BADNAME`.
2. `6 shop.test A`: `.10 ttl=4 calls=2`. `6 pine.test A`: `.20,.21 ttl=100 calls=1`. `7 pine.test TXT`: `NODATA ttl=30 calls=1`. `8 new.test A`: `NXDOMAIN ttl=30 calls=1`. For oak A: at 19 `.10 ttl=5 calls=1`; at 23 `.10 ttl=1 calls=0`; at 24 `.11 ttl=5 calls=1`.
3. At 37, pine TXT: `ttl=30 calls=1`; then new A: `ttl=1 calls=0`. new A at 38: `NXDOMAIN ttl=30 calls=1`; at 40: `ttl=28 calls=0`; at 68: `.30 ttl=10 calls=1`. `68 a.loop.test A`: `LOOP calls=2`. `69 b.loop.test A`: `LOOP calls=0`. `70 c2.test A`: `.99 ttl=60 calls=9`. `70 c1.test A`: `TOOLONG calls=1`.
4. `75 dead.test A`: `NXDOMAIN ttl=20 calls=2`. `80 old.test A`: `.40 ttl=10 calls=1`. `down`. old at 89: `ttl=1 calls=0`; at 90: `.40 ttl=0 calls=1 stale`. `96 dead.test A`: `NXDOMAIN ttl=0 calls=1 stale`; at 105: `SERVFAIL calls=2`. old at 149: stale, `calls=1`; at 150: `SERVFAIL calls=1`. `150 shop.test A`: `SERVFAIL calls=1`. `up`. `151 old.test A`: `.40 ttl=10 calls=1`.

## Hints

- Cache single steps, not whole chains.

## Extra challenge

Limit the cache size and remove the entry that expires soonest.
