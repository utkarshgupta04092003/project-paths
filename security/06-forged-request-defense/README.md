# 06. Forged Request Defense

Build a play-points app that another page can secretly command, then stop it. This attack, called cross-site request forgery, abuses a signed-in browser.

**Time:** about 10–15 hours

Before you start, you should know forms, cookies, sessions, request headers and the meaning of GET and POST.

Run both pages on your computer and test only your own app. Points are imaginary.

## What to build

- Signed-in users see their balance and send points with `POST /transfer`, fields `to` and `amount`. Success returns `200`.
- Amount is a whole number from 1 to the balance. The recipient must be another existing user. Otherwise return `400`.
- `GET /transfer` returns `405`. A signed-out POST returns `401`.
- Require a random per-session token (a secret form value) and the exact `Origin` header `http://127.0.0.1:8100`. A missing or wrong value returns `403`.
- Check in this order: method, session, token and origin, fields.
- Simultaneous transfers never overspend. Balances survive restart; sessions may end.

## Sample data and attacks

Accounts: mira 100 points, dev 50, noor 0, with made-up passwords stored using vetted password hashing. Run the app at `http://127.0.0.1:8100` and a second server at port `8200`.

The weak `/transfer` accepts GET or POST, checks only the session and fields, and sets a session cookie without `SameSite`.

On port 8200, make two pages:

```text
post page: hidden form with POST to app /transfer, to=noor, amount=10;
           submit it when the page opens
image page: <img src="http://127.0.0.1:8100/transfer?to=noor&amount=10">
```

## Build and check

1. Build the weak app and sign in as mira. Open each attack from `127.0.0.1:8200` once. Mira has 80 and noor 20.
2. Reset balances. Add the POST-only rule and token, sign in again, and repeat: image gets `405`, form gets `403`, balances stay 100, 50, 0. Use the real form to send dev 30: balances 70, 80, 0.
3. Add the origin check. Send direct requests with mira's session: correct token and origin sending noor 5 succeeds. Wrong token, dev's token, or origin port 8200 gets `403`. With correct protections, amounts 0, -5 or 66, or recipient mira or zed, get `400`. Balances are 65, 80, 5.
4. Set `SameSite=Lax` and sign in again. Open the form attack at `localhost:8200`: `401`. At `127.0.0.1:8200`: `403`, because another port is still the same site. As mira, send two transfers of 40 to dev together: one `200`, one `400`. After restart: 25, 120, 5.

## Hints

- Another origin can submit a form but cannot normally read your page. Do not enable cross-origin reading.
- Check and move points in one transaction (an all-or-nothing change).

## Extra challenge

Require the password again before transfers above 20 points.
