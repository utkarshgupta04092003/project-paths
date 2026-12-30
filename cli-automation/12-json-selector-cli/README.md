# 12. JSON Selector CLI

Build a tool that pulls one value, or a list of values, out of a JSON file (a common text data format). It helps people use settings and API replies in shell scripts.

**Time:** about 8–11 hours

Before you start, you should know how to work with nested maps and lists, use a JSON library, and split text into tokens (small meaningful pieces).

## What to build

- `jsel [--raw] [--default JSON] [--type TYPE] PATH [FILE]` reads `FILE`, or standard input. Accept CRLF or LF.
- A path is field names and `[N]` steps, such as `a.b[0].c`, or starts with `[`. A name uses letters, digits, `_` and `-`. `N` is `*` or a whole number from 0, without extra leading zeros. Check the path before reading any input.
- A step is missing if the field or index does not exist, or the value has the wrong kind (such as `[0]` on a map). `null`, `false` and `0` are real values.
- `[*]` applies the rest of the path to every list item. Collect the results into one flat list in order, leaving out items where the rest is missing. No results gives `[]`.
- Print compact JSON (no extra spaces), map keys in character-code order, then LF on every system. `--raw` prints a string without quotes or escapes.
- `--default` prints its value only when the path is missing. `--type` (`string`, `number`, `boolean`, `null`, `array` or `object`) checks a value found in the file.
- Exit with 0 for success; 1 if missing (print nothing); 2 for `invalid path: PATH` or bad options; 3 for an unreadable file or bad JSON; 4 for `expected TYPE, got TYPE`. Errors go to standard error.

## Sample file

Save as `team.json`.

```json
{"team": {
  "name": "Rockets", "count": 4, "open": false, "lead": null,
  "note": "line one\nline two",
  "members": [
    {"name": "Ari", "active": true, "score": 0, "tags": ["dev", "ops"]},
    {"name": "Jo", "active": null, "score": 12, "tags": []},
    {"name": "Mei", "tags": ["design"]},
    {"name": "Sam \"S\"", "active": false, "score": -3}
  ],
  "rooms": {"2": "blue", "first-floor": {"desks": 8, "area": 40}}
}}
```

## Build and check

Put each path in quotes, because some shells treat `[ ]` specially.

1. `jsel "team.members[1].name" team.json` prints `"Jo"`. `team.members[1].active` prints `null`, `team.open` prints `false`, and `team.members[0].score` prints `0`, all with exit code 0. `team.members[2].active`, `team.members[4]`, `team.lead.name` and `team.rooms[2]` exit with 1.
2. `team.rooms.2` prints `"blue"`. `team.rooms.first-floor` prints `{"area":40,"desks":8}`. `--raw "team.members[3].name"` prints `Sam "S"`, and `--raw team.note` prints two lines. `--default 5` gives `5` for `team.members[2].score` but `null` for `team.members[1].active`.
3. `team.members[*].name` prints `["Ari","Jo","Mei","Sam \"S\""]`. `team.members[*].active` prints `[true,null,false]`. `team.members[*].tags[*]` prints `["dev","ops","design"]`. `team.members[1].tags[*]` prints `[]`. `team.name[*]` exits with 1.
4. `team.members[foo]`, `team.members[01]`, `team.members[-1]`, `team..name` and `team.` exit with 2, even when the file does not exist. `team.name` with a missing file, or a file holding `{"a":`, exits with 3. `--type number team.count` prints `4`; `--type string team.count` exits with 4.

## Hints

- Turn the path into a list of steps first.
- Keep "not found" separate from the value `null`.

## Extra challenge

Add quoted bracket steps, such as `["app.name"]`, for field names containing a period.
