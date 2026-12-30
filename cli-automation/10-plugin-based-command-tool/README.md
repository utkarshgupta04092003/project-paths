# 10. Plugin-Based Command Tool

Build a command tool that gains new commands from plugins (add-on programs) without changing its own code. It helps a team share small utilities behind one command.

**Time:** about 28–40 hours

Before you start, you should know how to run child processes (programs your program starts), exchange JSON (a text data format), validate untrusted data, and design clear errors.

## What to build

- `kit --plugins DIR list`, `help COMMAND`, `run COMMAND ARGS...`, `disable NAME` and `enable NAME`. Disabled state survives restarts.
- Each plugin folder has `plugin.json`: `name`, `version`, `api`, `commands` (each with `name` and `help`), `run` (program and arguments), and optional `timeoutMs` (default 5000). Run it from that folder, without a shell.
- Load folders in name order. Skip with `skipped FOLDER: REASON`: `bad manifest` (unreadable or missing fields), `unsupported api` (not 1), `duplicate name`, or `duplicate command COMMAND`. The first one wins, even while disabled.
- Send one input line, `{"api":1,"command":"sum","args":["2","3"]}`. Expect one JSON line: `{"ok":true,"output":"5"}` or `{"ok":false,"error":"..."}`. Print the output or error.
- Exit with 0 for success; 1 for `ok:false`; 2 for unknown or disabled commands and bad usage; 3 for `plugin NAME failed: timeout`, `exit N` or `bad reply`, checked in that order.
- `list` prints `NAME VERSION COMMANDS` by plugin name, adding ` (disabled)` as needed. `help` prints `COMMAND: HELP (NAME VERSION)`. Neither `list` nor `help` starts a plugin.

## Sample plugins

Write these, all version `1.0.0` and api 1 unless shown.

| Folder and name | Command | Behaviour |
| :--- | :--- | :--- |
| `words` | `count` | number of space-separated words in all arguments |
| `maths` | `sum` (help: `Add whole numbers`) | total; non-number gives `not a number: VALUE` |
| `badjson` | `garble` | prints `hello` |
| `crash` | `boom` | exits with 9 |
| `sleepy` | `nap` | waits 60 seconds; `timeoutMs` 1000 |
| `future` | `fly` | api 2 |
| `zz-copycat`, name `copycat` | `sum` | any |

Also create `notjson/plugin.json` containing `{`.

## Build and check

1. `list` prints `badjson`, `crash`, `maths`, `sleepy`, `words`, each with version and command. It reports `future: unsupported api`, `notjson: bad manifest`, `zz-copycat: duplicate command sum`.
2. `run sum 2 3 4` prints `9`; `run count "the quick fox"` prints `3`; `run count` prints `0`. `run sum 2 x` prints `not a number: x`, exit 1. `help sum` prints `sum: Add whole numbers (maths 1.0.0)`.
3. `run garble` gives `bad reply`, `run boom` gives `exit 9`, `run nap` gives `timeout` after about 1 second; all exit with 3. `run frob` exits with 2.
4. Run `disable maths`. In a new terminal, `list` marks it disabled, and `run sum 1` exits with 2; `copycat` does not take over. Enable it: `run sum 1` prints `1`. Add a `shout` plugin whose `shout` command capitalises text. Without editing `kit`, `run shout hello` prints `HELLO`.

## Hints

- Treat every manifest and reply as untrusted.
- Plugins run with your permissions, so use only ones you wrote.

## Extra challenge

Support api 2, where a plugin can send progress lines before its final reply, while api 1 still works.
