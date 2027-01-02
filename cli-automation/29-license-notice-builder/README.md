# 29. License Notice Builder

Build a tool that turns a list of third-party parts (code written by others) into one notice file with their license texts. It helps a team ship software with the credits it owes.

**Time:** about 6–9 hours

Before you start, you should know JSON, sorting by more than one key, and how line endings differ.

## What to build

- `notice MANIFEST POLICY --out FILE [--check]`. The manifest lists components; license files sit beside it. The policy lists allowed license IDs.
- Ignore components with `"dev": true`. Two identical entries count once. Same name and version with other differences is `conflicting entries`.
- Errors are `NAME VERSION: REASON`, where the other reasons are `license not allowed: ID` and `missing file F`. Print all errors, sorted by name, and write nothing.
- Compare texts after changing CRLF to LF, trimming each line's end, and removing blank lines at the start and end. Components with the same ID and text share one block.
- Sort by name, ignoring case, then by version number part by part (1.9 before 1.10). Number blocks in order of first use.
- Write exactly the layout in step 1, with LF and one final line break. A blank copyright becomes `no copyright given`.
- `--check` writes nothing: exit with 0 if `FILE` already matches, else 1. Errors also exit with 1; bad usage or unreadable JSON exits with 2.

These licenses are made up. This is practice, not legal advice.

## Sample files

`policy.json` is `{"allowed": ["Open-A", "Open-B"]}`. `parts.json`:

```json
[
{"name":"zlib-lite","version":"2.0","license":"Open-A","copyright":"2029 Zed","file":"a.txt"},
{"name":"Arrow","version":"1.10","license":"Open-A","copyright":"2030 Mira","file":"a-copy.txt"},
{"name":"Arrow","version":"1.9","license":"Open-A","copyright":"2028 Mira","file":"a.txt"},
{"name":"bolt","version":"0.3","license":"Open-B","copyright":"","file":"b.txt"},
{"name":"crate","version":"4.1","license":"Open-B","copyright":"2030 Sam","file":"b-new.txt"},
{"name":"dune","version":"1.0","license":"Open-A","copyright":"2030 Lee","file":"a-old.txt"},
{"name":"echo","version":"5.0","license":"Open-A","copyright":"2027 Kai","file":"a.txt"},
{"name":"echo","version":"5.0","license":"Open-A","copyright":"2027 Kai","file":"a.txt"},
{"name":"testkit","version":"3.0","license":"Closed-X","copyright":"2030 Ivy","file":"x.txt","dev":true},
{"name":"Fog","version":"2.2","license":"Open-B","copyright":"2030 Noor","file":"b.txt"}
]
```

Write license files by script. `\n` is LF, `\r` is CR.

| File | Contents |
| :--- | ---: |
| `a.txt` | `You may use this.\nKeep this notice.\n` |
| `a-copy.txt` | `You may use this. \r\nKeep this notice.\r\n\r\n` |
| `a-old.txt` | `You may use this.\n\nKeep this notice.\n` |
| `b.txt` | `Share changes openly.\n` |
| `b-new.txt` | `\nShare changes openly.  \n` |

## Build and check

1. Expect:

   ```text
   THIRD-PARTY NOTICES

   Arrow 1.9 [1] 2028 Mira
   Arrow 1.10 [1] 2030 Mira
   bolt 0.3 [2] no copyright given
   crate 4.1 [2] 2030 Sam
   dune 1.0 [3] 2030 Lee
   echo 5.0 [1] 2027 Kai
   Fog 2.2 [2] 2030 Noor
   zlib-lite 2.0 [1] 2029 Zed

   [1] Open-A
   You may use this.
   Keep this notice.

   [2] Open-B
   Share changes openly.

   [3] Open-A
   You may use this.

   Keep this notice.
   ```

2. Reverse the manifest order: the bytes are identical and `--check` exits with 0. Change one copyright: it exits with 1. Undo it.
3. Delete `a-old.txt`, add `gale` 1.0 (license `Share-C`, file `b.txt`) and a second `bolt` 0.3 with copyright `2030 Bo`. Errors are for `bolt` (conflict), `dune` (missing file) and `gale` (not allowed). The old notice stays.
4. Restore the files, then delete both `Arrow` entries. Now `Open-B` is `[1]`, `dune` is `[2]`, and `echo` and `zlib-lite` are `[3]`.

## Hints

- Clean the data fully before producing any output.

## Extra challenge

Allow a component to offer a choice of two licenses.
