# 08. Secret Leak Scanner

Build a command that finds passwords and keys left in project files. It helps developers catch leaks before sharing code.

**Time:** about 12–18 hours

Before you start, you should know how to walk folders, match text patterns, use exit codes (numbers returned when a command ends) and make a version-control commit.

Scan only folders you own on your computer. Every secret here is made up.

## What to build

- `scan <folder>` prints `path:line rule preview`, sorted by path, line, then rule. Use relative paths with `/`. The preview is the first four characters of the matched value plus `****`. The matched value is the quoted text, the demo token, or the whole private-key line from `-----BEGIN`.
- `private-key`: a line containing `-----BEGIN` and `PRIVATE KEY-----`.
- `demo-token`: `dmk_` plus exactly 24 English letters or digits, with no letter, digit or underscore touching either end.
- `assigned-secret`: a name of letters, digits or underscores containing `password`, `secret` or `token` (any case), optional spaces, `=` or `:`, optional spaces, and a double-quoted value of 8 or more characters. Ignore `changeme`, `example`, and values starting `${`.
- Skip `.git`, files over 1 MB, files containing a zero byte, and lines containing `scan:ignore`.
- Exit 0 for no findings, 1 for findings, 2 for errors.
- `--write-baseline <file>` saves fingerprints (SHA-256 of path, rule and matched value, separated by line breaks), then exits 0. `--baseline <file>` hides them. Repeated matches share a fingerprint.

## Sample project `shop`

```text
== app.txt
# demo shop
db_password = "maple-otter-91"
api_token = "dmk_A1b2C3d4E5f6G7h8I9j0K1l2"
greeting = "hello there friend"
== config.txt
Secret_Key: "q7-lantern-cove"
admin_password = "changeme"
token = "${SHOP_TOKEN}"
password = "short"
test_password = "blue-fixture-55" # scan:ignore
== keys/demo.pem
-----BEGIN PRIVATE KEY-----
NOT-A-REAL-KEY
-----END PRIVATE KEY-----
== notes.txt
Old key: dmk_tooShort123
Copy: xdmk_A1b2C3d4E5f6G7h8I9j0K1l2
```

The `==` lines name files; do not type them. Also make `data.bin` with a zero byte followed by `password="maple-otter-91"`.

## Build and check

1. Scan: five findings, exit 1: app line 2 assigned; app line 3 assigned and demo; config line 1 assigned; key line 1 private-key. No full value appears. A missing folder exits 2.
2. Write a baseline outside `shop`. Scanning with it exits 0. Add a blank line atop app.txt: still 0. Append `backup_password = "cedar-finch-08"` to config.txt: one finding at line 6.
3. Repair without the baseline: change the four exposed values to `${NAME}` placeholders and delete the key. Exit 0. Put new fake values in a settings file outside the project.
4. Add a pre-commit hook (a check run before saving a commit). Adding `token = "river-badge-2031"` blocks the commit; removing it allows it.

## Hints

- Separate file walking, matching and printing.
- A secret already shared must be replaced, not merely deleted.

## Extra challenge

Scan earlier commits too.
