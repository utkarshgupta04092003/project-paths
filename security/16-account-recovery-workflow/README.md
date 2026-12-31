# 16. Account Recovery Workflow

Build "forgot my password" for a small app, using a fake mailbox. It helps people get back into an account without letting strangers in.

**Time:** about 10–14 hours

Before you start, you should know server routes, sign-in sessions, password hashing and time-controlled tests.

Run it on your own computer. No real mail is sent. Use vetted libraries for password hashing, hashes and secure random values; never invent your own.

## What to build

- `POST /login` takes `address` and `password`: `200` with a new session, or `401`. `GET /me` returns `200` or `401`.
- `POST /recover` takes `address` and always returns `202` with the same body. For a known account, write a mail containing a random token (a hard-to-guess secret, at least 128 bits) to a fake mail sink: a local file or list.
- Store only a hash (one-way fingerprint) of each token.
- `POST /reset` takes `token` and `password`: `200` on success, otherwise the same `400` reply. Passwords are 8–64 characters; an invalid one does not use up the token.
- A token expires when 15 minutes old, works once, and stops working when a newer mail is sent for that account.
- Send at most three recovery mails per account in any 60 minutes (age below 60). A suppressed request cancels nothing.
- Success ends all that account's sessions.
- Accounts, tokens and mail history survive restart.
- In test mode, `POST /test/clock` with `minute` sets the time and returns `204`.

## Sample data

Accounts: `ari@example.test` / `maple-signal-31`, `bo@example.test` / `quiet-anchor-44`, `cy@example.test` / `paper-comet-72`. The address `zed@example.test` has no account.

At minute 0, sign Ari in twice (two clients) and Bo once. Name Ari's mail tokens A1, A2 and so on, and Bo's B1, B2.

## Build and check

1. At minute 0, request recovery for Ari and zed. Status and body match. The sink has one mail, with A1. The account store does not contain the text of A1.
2. At minute 4, reset A1 with `short`: `400`. Then use `new-harbor-58`: `200`. Both Ari sessions get `401`; Bo's gets `200`. The old password gets `401`, the new one `200`. Reusing A1 gets `400`.
3. At 5, request again (A2). At 20, A2 gets `400`. At 21, request (A3). At 22, request again: `202` but no new mail. At 23, A3 succeeds with `cedar-lantern-19`.
4. At 60, request for Ari: A4 arrives because the minute-0 mail has left the window. Also request for Bo (B1), and again at 61 (B2). B1 gets `400`. Send two B2 resets together: one `200`, one `400`. Restart, set minute 74, and reset A4: `200`. The sink holds six mails; cy's password still works.

## Hints

- Mark a token used in the same all-or-nothing change that sets the password.
- Look for differences between known and unknown addresses in status, body and headers.

## Extra challenge

Unknown addresses may answer faster. Measure both many times and reduce the difference.
