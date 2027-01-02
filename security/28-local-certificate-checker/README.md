# 28. Local Certificate Checker

Build a tool that explains whether a server certificate (its signed identity document) should be trusted for a name. It helps operators find problems before users see warnings.

**Time:** about 10–15 hours

Before you start, you should know the idea of public and private keys, dates in UTC and how to run a local server.

## What to build

- Use a vetted library or tool to create certificates and verify them. Never write your own signature or chain checking.
- Inputs are a leaf (server certificate), any intermediates (certificates linking it to a root), one trusted root, the requested name and the check time. Check for server use.
- Print `chain`: `ok`, `expired`, `not_yet_valid`, `wrong_purpose`, or `untrusted` for any other failure.
- Separately print `name`: `match` or `mismatch`. Use only the Subject Alternative Name (SAN) list, never the Common Name (CN). Switch off any CN fallback. An IP address matches only an IP entry.
- `accept` is `yes` only for `ok` plus `match`.
- For an `ok` chain, print whole days left on the leaf, rounded down. Below 30, add `soon`.

## Sample certificates

Root R is trusted (2026-01-01 to 2036-01-01). R signs intermediates I (to 2031-01-01) and J (to 2027-01-01), both from 2026-01-01. Root X is not trusted. Dates start at 00:00 UTC unless a time is shown. By default a leaf is signed by I, valid 2027-01-01 to 2028-01-01, for server use, with SAN `shop.test`.

| Leaf | Difference from default |
| :--- | :--- |
| web | SAN `shop.test`, `api.shop.test` |
| wild | SAN `*.shop.test` |
| cn | CN `shop.test`, no SAN |
| ip | SAN IP `127.0.0.1` |
| text-ip | SAN DNS name `127.0.0.1` |
| old | ends 2027-06-01 11:00 |
| early | starts 2027-06-01 13:00 |
| d30 | ends 2027-07-01 12:00 |
| d29 | ends 2027-07-01 11:00 |
| via-j | signed by J |
| lone | supply no intermediate |
| rogue | signed by X; supply X as an extra |
| self | signs itself |
| by-web | signed by web's key; supply web and I |
| client | for client use only |
| broken | copy of web with its last signature byte changed |

## Sample checks

Check at 2027-06-01 12:00:00 UTC.

1–3: web as `shop.test`, `API.SHOP.TEST`, `admin.shop.test`. 4–6: wild as `a.shop.test`, `shop.test`, `a.b.shop.test`. 7: cn as `shop.test`. 8–9: ip and text-ip as `127.0.0.1`. 10: old as `shop.test`. 11: old as `other.test`. 12–21: early, d30, d29, via-j, lone, rogue, self, by-web, client, broken, all as `shop.test`.

## Build and check

1. Make the certificates. Checks 1, 2, 4 and 8 are accepted. Checks 3, 5, 6, 7 and 9 are `ok` but `mismatch`.
2. Add time results. 10 is `expired`, `match`; 11 is `expired`, `mismatch`; 12 is `not_yet_valid`; 15 is `expired`. Check 13 has 30 days with no `soon`; 14 has 29 and `soon`.
3. Finish the chain results. 16–19 and 21 are `untrusted`; 20 is `wrong_purpose`. In total, 6 checks are accepted.
4. Make a fresh web leaf valid around today, with SAN `localhost`. Serve it with I on `127.0.0.1`. Your client trusts only R and connects successfully as `localhost`, but fails as `shop.test`. It never adds R to your system's trust store.

## Hints

- CA certificates need permission to sign certificates, and leaves must not have it.
- A certificate sent by the server is not trusted just because it was sent.

## Extra challenge

Scan a folder and list certificates by days left.
