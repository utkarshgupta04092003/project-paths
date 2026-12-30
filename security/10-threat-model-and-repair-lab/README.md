# 10. Threat Model and Repair Lab

Build a weak tool-lending app, map what could go wrong, and repair it. A threat model is a written list of assets, risks and defenses.

**Time:** about 28–40 hours

Before you start, you should know web routes, SQL, password hashing, access control, automated tests and simultaneous requests.

Test only your own app, running locally with made-up data.

## What to build

- `POST /login` takes `name`, `password`; return `200` with a random token, sent later in a request header. Failures give identical `401` replies.
- Public `GET /tools?name=` returns visible tools, optionally matching exactly. `GET /tools/{id}` shows a visible tool and reviews.
- Signed-in `POST /reviews` takes `toolId` and 1–200 characters of `text`, returning `201`. Show it as text.
- Signed-in `POST /loans` takes `toolId`, `days` (whole 1–14); return `201`. Borrower is the signed-in user. Invalid days get `400`, hidden or missing tools `404`, already lent `409`.
- `GET /loans/{id}` and `POST /loans/{id}/return` give the borrower or keeper `200`; others get `404`. Returning twice gets `409`.
- Protected requests without sign-in get `401`. Data survives restart.
- Produce a data-flow diagram and risk table: threat, proof, fix, test.

## Sample data and weak code

Members: mira `tulip-orbit-31`, dev `cedar-quill-62`; keeper: noor `pearl-wagon-18`. Tools: 1 Drill, 2 Ladder, 3 Saw, 4 Builder's Square, 5 Master Key (hidden). Loan 1: mira, Ladder, 7 days, active. New loan IDs count upward.

Plant these flaws:

```text
F1 store passwords as plain text
F2 login says "no user" or "bad password"
F3 search starts with "SELECT id, name FROM tools WHERE hidden = 0",
   then appends " AND name = '" + name + "'" when name is nonempty
F4 put review text directly into HTML
F5 loan read and return check sign-in, not owner
F6 borrow trusts optional body.borrower and any days value
F7 borrow checks availability, pauses 200 ms without blocking others, then saves
```

## Build and check

1. Build the weak app. Before repairing, draw it and record at least two extra risks, with reasons to accept or defer them.
2. Prove flaws, resetting between tests: find a password in storage; see two login messages; search `' OR '1'='1` and get all five tools; show a review `<script>alert('BOO')</script>`; dev reads and returns loan 1; dev borrows Saw for 999 days as mira; mira and dev both borrow Drill together.
3. Fix each and repeat: no plain passwords; identical login replies; empty search; no script; both dev loan requests get `404`; 999 gets `400`; with 3 days, forged borrower becomes dev; simultaneous borrowing gives one `201`, one `409`.
4. Reset once. Noor returns loan 1 (`200`), then again (`409`). Dev borrows Ladder for 14 days: loan 2. Mira cannot return it (`404`). Saw days 0 or 15 get `400`; signed-out borrowing gets `401`; tool 5 gets `404`. Restart. Mira borrowing Ladder gets `409`.

## Hints

- At every arrow in your diagram, ask what the sender could change.
- Make availability a database-enforced rule or one locked action.

## Extra challenge

Ask another student to review your threat model against your local copy.
