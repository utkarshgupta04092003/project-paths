# 30. Trusted Webhook Receiver

Build an endpoint that takes payment notices from another system and acts on each real one once. A webhook is a request that a system sends when something happens.

**Time:** about 10–15 hours

Before you start, you should know HTTP headers and status codes, JSON, database transactions (all-or-nothing changes) and fake clocks.

## What to build

- `POST /hooks` has headers `X-Id`, `X-Time` (whole seconds) and `X-Signature` (one or more values separated by spaces).
- A signature is the lowercase hexadecimal HMAC-SHA-256 (a fingerprint made with a shared secret) of `id.time.body`, using the exact body bytes. Use a vetted library and its constant-time comparison (timing does not reveal matching characters).
- Keys are the text `old-test-secret` and `new-test-secret`. The old one works while now is below 2000. Any one signature matching any active key is enough.
- Check in order: missing or badly formed header `400`; no match `401`; time more than 300 seconds from now, either way, `401`; invalid body `422`; known ID `200 duplicate`.
- The body has `type` (`paid` or `refunded`), `order` (text) and `amount` (whole, above 0). A refund above the order's balance gets `409`.
- Success changes the balance and returns `200 accepted`. Remember the ID in the same transaction. Rejected requests do not reserve IDs.
- Balances and IDs survive restart. Tests set the clock ("now", in seconds).

## Sample deliveries

`paid A 50` means body `{"type":"paid","order":"A","amount":50}`. `bad` is signed with an unrelated key.

| # | Now | ID, time | Key | Body or change |
| :--- | ---: | ---: | ---: | :--- |
| 1 | 1000 | e1, 1000 | old | paid A 50 |
| 2 | 1005 | e1, 1000 | old | repeat of 1 |
| 3 | 1010 | e2, 1010 | new | paid B 30 |
| 4 | 1020 | e3, 1020 | bad | paid A 999 |
| 5 | 1021 | e3, 1021 | old | paid A 20 |
| 6 | 1030 | e4, 1030 | old | paid A 7, changed to 70 after signing |
| 7 | 1040 | e5, 740 | new | paid B 5 |
| 8 | 1041 | e6, 740 | new | paid B 100 |
| 9 | 1050 | e7, 1350 | new | paid B 1 |
| 10 | 1050 | e8, 1351 | new | paid B 100 |
| 11 | 1060 | e9, 1060 | new | refunded C 10 |
| 12 | 1070 | e10, 1070 | new | paid C 10 |
| 13 | 1080 | e9, 1080 | new | refunded C 10 |
| 14 | 1090 | e1, 1090 | new | paid A 500 |
| 15 | 1100 | e11, 1100 | bad and new | paid A 5 |
| 16 | 1110 | e12, soon | new | paid A 1 |
| 17 | 1120 | e13, 1120 | none | no signature header |
| 18 | 1130 | e14, 1130 | new | paid A -5 |
| 19 | 1400 | e1, 1000 | old | repeat of 1 |
| 20 | 1999 | e15, 1999 | old | paid A 1 |
| 21 | 2000 | e16, 2000 | old | paid A 100 |

## Build and check

1. Write the signing helper. Key `Jefe` with message `what do ya want for nothing?` gives `5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843`.
2. Build checking and balances. Rows 1, 3, 5, 7, 9, 12, 13, 15 and 20 are `accepted`.
3. Check the rest: 2 and 14 are `duplicate`; 4, 6, 8, 10, 19 and 21 are `401`; 11 is `409`; 16 and 17 are `400`; 18 is `422`. Balances: A 76, B 36, C 0.
4. Restart. At 2010, send e2 (time 2010, new key, paid B 30): `duplicate`. Send two identical e17 deliveries (time 2010, paid B 4) together: one `accepted`, one `duplicate`. B is 40.

## Hints

- Verify before parsing. Re-written JSON may not have the same bytes.
- A unique ID rule in storage settles simultaneous requests.

## Extra challenge

Write a sender that retries with growing delays and a fresh time and signature.
