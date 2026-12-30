# 05. Access Control Audit

Build a notes service that lets people do too much, audit every action, and fix it. It helps a club keep members' records under the right control.

**Time:** about 10–14 hours

Before you start, you should know how sign-in sessions work, how to write server routes, and how to write automated tests.

Test only your own app, running on your computer.

## What to build

- Signed-out requests get `401`. A missing note gets `404` for signed-in users.
- Members can create (`201`), read (`200`), edit (`200`) and delete (`204`) their own notes. Text is 1–100 characters, otherwise `400`.
- Another member gets `404`, hiding whether the note exists. An admin may read and delete any note, but editing another person's note gets `403`.
- `GET /admin/users` gives admins `200` and members `403`.
- The server sets a new note's owner from the session. `PUT /profile` changes only `displayName` and returns `200`; extra fields are ignored.
- Data survives restart.

## Sample data and weak code

Accounts: `mira` and `dev` are members; `noor` is an admin. Give each a made-up password, store it with vetted password hashing, and add `POST /login`.

Notes by ID: 1 mira, `Buy seeds`; 2 mira, `Call hall`; 3 dev, `Fix shed`; 4 noor, `Order badges`.

```text
GET/PUT/DELETE /notes/{id}: require sign-in, then act if it exists
POST /notes: owner = body.owner if present, else current user
GET /admin/users: require sign-in, return users
                  (only the page hides this link)
PUT /profile: copy every body field onto the current user record
```

## Expected access

| Request | Signed out | mira | dev | noor |
| :--- | ---: | ---: | ---: | ---: |
| GET /notes/1 | 401 | 200 | 404 | 200 |
| PUT /notes/1 | 401 | 200 | 404 | 403 |
| DELETE /notes/1 | 401 | 204 | 404 | 204 |
| GET /admin/users | 401 | 403 | 403 | 200 |

## Build and check

1. Build the weak app. Test all 16 cells, resetting data before each. Six differ. As dev, send `owner: "mira"` to create a note: mira owns it. Send `role: "admin"` to your profile: dev can list users.
2. Reset. Fix note permissions. Now 14 cells match.
3. Fix admin checks and both extra-field flaws. All 16 match. Dev's forged owner creates a dev note. His forged role stays ignored, and the user list gets `403`.
4. Run everything automatically. In separate mira and dev browser sessions, create a note as mira. Dev requests its ID straight from the server and gets `404`. Restart; mira can still read it.

## Hints

- Put permission decisions in one place and deny anything no rule allows.
- A hidden button does not stop a direct request.

## Extra challenge

Keep a log of refused requests without recording passwords or session IDs.
