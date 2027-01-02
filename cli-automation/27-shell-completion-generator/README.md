# 27. Shell Completion Generator

Build a tool that reads a description of a command and produces Tab completion (suggestions when you press Tab) for it. It helps authors of command-line tools.

**Time:** about 9–13 hours

Before you start, you should know how a shell (the program that reads your commands) splits words, how to read JSON, and how to write a short script for Bash or PowerShell.

## What to build

- `tcomp complete SPEC --current=WORD [PREVIOUS...]` prints suggestions for `WORD`, one per line, in character-code order. Everything after `--current` is a word already typed. Prefixes are case-sensitive.
- Read previous words in order. A command name enters that command. Its options and all parents' options apply. An option with a `value` takes the next word, or uses `--name=value`.
- If the last previous word still needs a value, suggest its choices; for `file` print `__files__`; for `text` print nothing.
- If `WORD` is `--name=part`, suggest `--name=choice`.
- Else if `WORD` starts with `-`, suggest options. Leave out `hidden` ones, used ones (unless `repeat`) and conflicts of used ones (conflicts work both ways).
- Else suggest subcommands, or the command's one `argument` if not yet given. After `--`, suggest only the argument. An unknown command word gives nothing.
- Names and choices may use only letters, digits, `-` and `_`. A broken or unsafe spec prints `bad spec` and exits with 2; otherwise exit with 0.
- `tcomp generate SPEC --shell NAME` prints a completion script that calls `complete`. It turns `__files__` into the shell's own file completion. Both commands print LF line endings, even on Windows.

## Sample spec

Save as `tool.json`. The command `tool` need not exist.

```json
{"name": "tool",
 "options": [{"name": "--verbose"}, {"name": "--config", "value": "file"},
   {"name": "--color", "value": ["always", "auto", "never"]}],
 "commands": [
   {"name": "export", "argument": ["notes", "tasks", "users"], "options": [
     {"name": "--format", "value": ["csv", "json", "jsonl"]},
     {"name": "--file", "value": "file"}, {"name": "--force"},
     {"name": "--pretty", "conflicts": ["--raw"]}, {"name": "--raw"},
     {"name": "--tag", "value": "text", "repeat": true},
     {"name": "--debug-dump", "hidden": true}]},
   {"name": "remote", "commands": [
     {"name": "add", "argument": "text"},
     {"name": "remove", "argument": ["backup", "origin"]}]}]}
```

## Build and check

1. Commands: with an empty `WORD` and no previous words, get `export`, `remote`. A `WORD` of `--` gives `--color`, `--config`, `--verbose`. With an empty `WORD` after `--color auto remote`, get `add`, `remove`; after `remote remove`, `o` gives `origin`.
2. Options after `export`: `--f` gives `--file`, `--force`, `--format`. After `export --format csv --force`, `--f` gives `--file`. After `export --pretty`, `--` gives `--color`, `--config`, `--file`, `--force`, `--format`, `--tag`, `--verbose`.
3. Check these:

   | Previous words | `WORD` | Result |
   | :--- | ---: | ---: |
   | `export --raw` | `--p` | nothing |
   | `export --tag a --tag b` | `--t` | `--tag` |
   | `export --format` | `j` | `json`, `jsonl` |
   | `export` | `--format=j` | `--format=json`, `--format=jsonl` |
   | `export --file` | (empty) | `__files__` |
   | `--config export` | (empty) | `export`, `remote` |
   | `export --` | (empty) | `notes`, `tasks`, `users` |
   | `export users` | (empty) | nothing |
   | `remot` | (empty) | nothing |

4. Load the generated script: in Bash, `source` its file; in PowerShell, pipe the output to `Out-String | Invoke-Expression`. Typing `tool export --f` and Tab offers the three options; after `--file` it offers real files. Add the choice `$(x)` to the spec: `bad spec`, and no script.

## Hints

- Keep all the rules in `complete`; keep the shell script tiny.
- Check how your shell passes an empty current word.

## Extra challenge

Generate a script for a second shell and compare the two.
