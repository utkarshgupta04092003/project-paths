# 32. Multi-Tenant Settings Service

Build an API that keeps separate settings for several teams and records every change. It helps teams share one app without seeing or changing each other's choices.

**Time:** about 8–12 hours

Before you start, you should know how to read a token (a secret string that identifies the caller) from a request header, check what a user may do, and save related changes together.

## What to build

- Callers send `Authorization: Bearer <token>`. A missing or unknown token returns `401`. A user asking for another team, or an unknown team, gets `404`, so team names are not revealed.
- `GET /teams/{teamId}/settings` returns `200` with `teamId`, `revision`, and `settings`. A revision is a number that goes up with each saved change. Every team starts at revision 1.
- `PATCH` on the same path takes `baseRevision` (the revision the caller last saw) and `changes`, a set of setting names and new values. Only admins may change settings; members get `403`.
- Return `400` if `baseRevision` or `changes` is missing, `changes` is empty, or any name or value is not allowed. Save all changes in a request or none.
- If `baseRevision` is not the current revision, return `409`. Otherwise return `200` with the new settings. If no value actually differs, keep the same revision and add no history.
- Check in this order: token, team, role, body, revision.
- `GET /teams/{teamId}/settings/history` returns `200` with `entries`, oldest first. Each has `revision`, `changedBy`, and `changes` with `from` and `to` for each changed setting. Members may read it.
- Keep everything after a restart.

## Sample setup

| Token | User | Team | Role |
| :--- | ---: | ---: | ---: |
| `ana-token` | ana | team-a | admin |
| `ben-token` | ben | team-a | member |
| `cleo-token` | cleo | team-b | admin |

| Setting | Allowed values | team-a starts | team-b starts |
| :--- | ---: | ---: | ---: |
| `displayMode` | light, dark | light | light |
| `weekStart` | monday, sunday | monday | sunday |
| `timeZone` | Asia/Kolkata, Europe/London | Asia/Kolkata | Europe/London |

## Build and check

1. Read settings. Ana reads team-a and Cleo reads team-b. Both get revision 1 and their starting values. A request with no token returns `401`.
2. Change one team. Ana sets `displayMode` to dark with base revision 1 and gets revision 2. Cleo still sees light at revision 1. Ana sends the same request again and gets `409`. With base revision 2, it returns `200`, still at revision 2.
3. Check permissions. Ana reading or changing team-b gets `404`, as does reading `team-z`. Ben can read team-a but gets `403` when changing it.
4. Reject and race. With base revision 2, Ana sends `weekStart` sunday and `displayMode` blue. She gets `400`, and `weekStart` stays monday. Then send together, both with base revision 2: `weekStart` to sunday, and `timeZone` to Europe/London. One returns revision 3 and the other `409`. Restart. History has two entries, revisions 2 and 3, both by ana. Revision 2 shows `displayMode` from light to dark.

## Hints

- Take the user's team from the token, never from something the client claims.
- Two requests may both see revision 2 before either saves. Make the check and the save one step.

## Extra challenge

Let an admin restore an earlier revision. The restore creates a new revision and never erases history.
