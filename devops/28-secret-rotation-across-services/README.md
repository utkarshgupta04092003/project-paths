# 28. Secret Rotation Across Services

Build a tool that replaces a shared secret (a password between programs) while every program keeps working. It helps a team rotate credentials without an outage.

**Time:** about 14–20 hours

Before you start, you should know how to run several local web services, send request headers, save state and use a controllable test clock.

## What to build

- A `ledger` service accepts calls carrying a secret and client name. Each secret has an ID such as `k1`. At most two are accepted. It records the time, client and key ID of every successful call. Wrong or revoked secrets get 401.
- Each client has its own secret file. An inventory lists the clients the tool manages.
- `start` makes a new random secret and lets the ledger accept old and new. It is refused while a rotation is open.
- `move CLIENT` writes the new secret, reloads the client and makes it call once. It succeeds only if the ledger sees the new ID from that client. Otherwise restore the old file and reload.
- `finish` revokes the old secret only if all listed clients have moved, no unlisted client used the old one since `start`, and 10 or more minutes have passed since its last use.
- `abort` moves changed clients back, verifies them, then revokes the new secret.
- State survives restarts. Output and logs show IDs, never secrets.

## Sample clients

| Client | Listed | How it reads its secret |
| :--- | ---: | ---: |
| shop | yes | on every call |
| mailer | yes | only at start or reload |
| report | yes | a job, run on demand |
| audit | no | a job someone forgot, run on demand |

Test switches: `mailer` can ignore reload, and `report` can exit with an error before calling.

## Build and check

Times are test-clock minutes. All start with `k1`.

1. At 0, call all four: 200. Run `start`; running it again is refused. At 1, all four still succeed with `k1`.
2. At 2, move `shop`. `finish` is refused. At 3, with `mailer` ignoring reload, its move fails, its file holds the old secret and it still gets 200. At 4, turn the switch off and move it. At 5, move a failing `report`: the move fails. At 6, repair and move it.
3. At 7, `finish` is refused and names `audit`. At 8, run `audit`: 200. At 9, add it to the inventory and move it. At 17, `finish` is refused. At 18, it succeeds. Now `k1` gets 401 and all four get 200 with `k2`.
4. At 20, `start` (`k3`) and move `shop`. Move `mailer` with a switch that kills the tool after writing the file. Restart the ledger and tool: `status` shows `shop` moved and `mailer` unfinished, and `k2` and `k3` both work. Move `mailer` again, then `abort`. `k3` gets 401, and all four get 200 with `k2`. Search all logs: no secret appears.

## Hints

- Writing a file does not prove that a program uses it.
- Record your intention before you change anything.
- The ledger knows who is still using the old secret. Ask it.

## Extra challenge

Rotate while each client calls every second, and prove that no call failed.
