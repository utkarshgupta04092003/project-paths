# 02. Safe Login and Sessions

Build a small login service with guessable sessions, take over your own test account, then fix it. It helps developers keep signed-in users safe.

**Time:** about 7–10 hours

Before you start, you should know how HTTP requests and cookies (small values the browser sends back) work, and how to view or edit a cookie in browser tools.

Test only this app, running on your own computer.

## What to build

- `POST /login` takes `name` and `password`. Return `200` and set a `session` cookie, or `401` for a wrong or missing value.
- `GET /me` returns `200` with the signed-in name, otherwise `401`.
- `POST /logout` returns `204`, even without a session. It ends that session on the server, not only in the browser.
- Each login creates a new session ID from a secure random generator, at least 128 bits long. Never reuse an ID sent by the browser.
- Set the cookie `HttpOnly` (scripts cannot read it), `SameSite=Lax` and `Path=/`. Add `Secure` when you serve over HTTPS.
- A session expires 15 minutes or more after its last accepted request, or 60 minutes or more after login.
- One person may have several sessions. A restart ends all of them.
- In test mode only, `POST /test/advance` with `minutes` moves the server clock and returns `204`.

## Sample weak code and accounts

Accounts: `mira` with `tulip-orbit-31`, and `dev` with `cedar-quill-62`. Store password hashes using a vetted library.

```text
counter = 0; sessions = empty map
login: if password is right:
         counter = counter + 1; sessions[counter] = name
         set cookie session=counter
me:    if cookie value is in sessions: return that name, else 401
logout: tell the browser to delete the cookie
```

## Build and check

1. Build the weak version. Log in as mira, then as dev in another browser session. Change mira's cookie from `1` to `2`: `/me` says `dev`. Copy a cookie, log out, and send the copy by hand: it still works.
2. Replace the IDs and set the cookie flags. Two mira logins give two different long values. A cookie of `2` gets `401`. Page script cannot see the cookie.
3. Keep two mira sessions. Copy one cookie, log it out, and replay it: `401`. The other still gets `200`. Log in while sending `session=chosen`: the reply sets a different value, and `chosen` gets `401`.
4. Log in. Four times, advance 14 minutes and call `/me`: each gets `200`. Advance 4 more and get `401` (60 minutes old). Log in again, advance 15, and get `401`.

## Hints

- Keep the creation time and last-used time with each session.
- Ask the server clock through one function so tests can move it.

## Extra challenge

Add "sign out everywhere" and prove it leaves other users signed in.
