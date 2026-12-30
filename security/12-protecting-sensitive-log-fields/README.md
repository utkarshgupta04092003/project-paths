# 12. Protecting Sensitive Log Fields

Build a logging helper that records what an app did without copying people's private data into the logs. It helps a team debug problems safely.

**Time:** about 7–10 hours

Before you start, you should know maps, JSON, and reading and writing text files.

All data here is made up. Every private value contains `zz`, so you can search for leaks.

## What to build

- Read one input per line. Write exactly one JSON object per line, and never crash.
- Use an allowlist (a list of what is permitted; everything else is left out). Every event needs `event` and `req`; `req` is 1–12 letters, digits or hyphens.
- All events may have `result` (`ok` or `fail`), `ms` (whole, 0–60000) and `errorCode` (`timeout`, `bad_input` or `denied`). `login` and `signup` may have `user` (non-empty text). `signup` may have `plan` (`free` or `paid`). `upload` may have `bytes` (whole, 0–10000000).
- Replace `user` with `userRef`: the first 12 hexadecimal characters (0–9, a–f) of an HMAC (a fingerprint that needs a secret key) of the lowercase name. Use a vetted library, such as your language's standard HMAC-SHA-256. Never invent your own. Read the key from a setting; without it, refuse to start.
- Leave out invalid values. `dropped` counts supplied fields, other than `event`, that were left out. `userRef` counts as written.
- Input that is not a JSON object, has an unknown event, or has a missing or invalid `req` produces only `{"event":"log_rejected"}`.

## Sample input

```text
{"event":"login","req":"r-01","result":"ok","user":"zz-mira","ms":12,"password":"zz-tulip"}
{"event":"login","req":"r-02","result":"fail","user":"ZZ-Mira","ms":8}
{"event":"login","req":"r-03","result":"fail","user":"zz-dev","ms":"fast"}
{"event":"signup","req":"r-04","result":"ok","user":"zz-noor","ms":0,"plan":"free","email":"zz-noor@example.test"}
{"event":"signup","req":"r-05","result":"ok","user":"zz-ana","ms":60000,"plan":"zz-gold"}
{"event":"upload","req":"r-06","result":"ok","ms":60001,"bytes":2048}
{"event":"upload","req":"r-07","result":"fail","bytes":0,"errorCode":"denied","file":{"name":"zz-salary.pdf"}}
{"event":"upload","req":"r-08","result":"fail","errorCode":"disk full for zz-mira"}
{"event":"login","req":"r-09\n{\"event\":\"login\"}","result":"ok","user":"zz-dev","ms":5}
{"event":"password_reset","req":"r-10","token":"zz-reset-7788"}
{"event":"login","result":"ok","user":"zz-ana","ms":3}
{"event":"login","req":"abcdefghijkl","result":"ok","user":"zz-dev","ms":7,"headers":{"cookie":"zz-session"},"note":"zz call me"}
{"event":"login","req":"abcdefghijklm","result":"ok","ms":7}
{"event":"login","req":"r-14","user":"zz-dev","password":"zz-oops
```

The last line is broken on purpose.

## Build and check

1. Write a careless logger that copies each line. Searching its output for `zz`, ignoring case, finds 12 lines.
2. Add the allowlist, value checks and rejection, leaving out `user` for now. You get 14 lines: inputs 9, 10, 11, 13 and 14 are rejected, and no line contains `zz`.
3. Add `userRef` and `dropped`. Input 2 has the same `userRef` as input 1. There are four different references among the nine accepted lines. The `dropped` values add up to 9; input 12 has 2. Input 6 keeps `bytes` but not `ms`.
4. Change the key: every `userRef` changes and nothing else does. Remove the key: the program refuses to start. Add `"ssn":"zz-123"` to input 2: its `dropped` becomes 1 and `zz` still never appears.

## Hints

- Build a new output object field by field. Do not copy the input and delete things.
- Let a JSON library do the escaping of text.

## Extra challenge

Write a test that invents 100 random extra field names and proves none of their values reach the output.
