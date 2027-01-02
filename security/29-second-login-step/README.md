# 29. Second Login Step

Add one-time codes from an authenticator app to a password sign-in. It helps protect an account when its password is stolen.

**Time:** about 10–15 hours

Before you start, you should know sessions, password hashing, persistent storage and tests with a fake clock.

## What to build

- Use vetted libraries for passwords, TOTP (time-based one-time passwords, RFC 6238), encryption and random values. Use SHA-1, 6 digits and 30-second steps, as authenticator apps commonly expect.
- Step number is seconds divided by 30, rounded down. Enrolment shows the secret and turns on after one correct code.
- A correct password gives only a ticket, not a session. It works while under 300 seconds old and ends after one success.
- Accept codes for the current step, one before or one after, only if that step is later than the last accepted step. Enrolment counts as accepted.
- A recovery code replaces the TOTP once. Ignore case, spaces and hyphens. Store only hashes. It does not change the last step.
- Five failed codes in a row, across tickets, lock the account for 300 seconds from the fifth. While locked, reply `429` and consume nothing. Success or lock end resets the count.
- Other failures get `401`; success gets `200`. A dead ticket does not count.
- Encrypt the stored TOTP secret with a key kept outside the database. All state survives restart.

## Sample data

Test secret: ASCII `12345678901234567890` (Base32 `GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ`). In test mode, mira's recovery codes are `AB12-CD34` and `EF56-GH78`. Enrol her at second 600 with the code for step 20.

`c20` means the code for step 20; `wrong` means a code matching none of the allowed steps. Each row uses a fresh ticket.

| # | Second | Sent | Reply |
| :--- | ---: | ---: | ---: |
| 1 | 605 | c20 | 401 |
| 2 | 630 | c21 | 200 |
| 3 | 640 | c21 | 401 |
| 4 | 645 | c22 | 200 |
| 5 | 650 | c21 | 401 |
| 6 | 660 | c22 | 401 |
| 7 | 690 | c23 | 200 |
| 8 | 750 | c24 | 200 |
| 9 | 755 | c25 | 200 |
| 10 | 840 | c26 | 401 |
| 11 | 841 | c30 | 401 |
| 12 | 842 | wrong | 401 |
| 13 | 843 | wrong | 401 |
| 14 | 844 | wrong | 401 |
| 15 | 845 | c28 | 429 |
| 16 | 846 | `AB12-CD34` | 429 |
| 17 | 1143 | c38 | 429 |
| 18 | 1144 | c38 | 200 |
| 19 | 1200 | `AB12-CD34` | 200 |
| 20 | 1201 | `AB12-CD34` | 401 |
| 21 | 1202 | `ef56gh78` | 200 |
| 22 | 1203 | c40 | 200 |

## Build and check

1. Check your library at seconds 59, 1111111109, 1111111111, 1234567890 and 2000000000. Codes are `287082`, `081804`, `050471`, `005924`, `279037`.
2. Add password, ticket and enrolment. Before the second step, a protected page refuses the ticket. Rows 1–9 give the replies shown.
3. Add limits and recovery. Rows 10–22 give the replies shown.
4. Make tickets at seconds 1300 and 1301. At 1600, send c53 with the first: `401`. With the second: `200`. Restart; at 1601, c53 with a new ticket gets `401`. Stored data shows no secret or recovery code in plain text.

## Hints

- Keep codes as text so leading zeros survive.
- Record an accepted step in the same all-or-nothing change that creates the session.

## Extra challenge

Let the user replace recovery codes after proving both sign-in steps again.
