# 04. Mini Shell

Build a shell (a program that reads commands and starts other programs). It helps you understand what your terminal does.

**Time:** about 14–20 hours

Before you start, you should know how to start a child process, use its input and output streams, and read its exit code (the number it returns when it ends).

## What to build

- Read commands line by line. Split at spaces; double quotes keep text together. Outside quotes, `|`, `<`, `>`, and `>>` are separate symbols. Never pass commands to another shell.
- Run programs from a `tools` folder, found relative to where your shell started. One lookup function may turn a name into a file or script to launch.
- `|` sends one program's output to the next; all run at once. `<` reads a file, `>` replaces one, and `>>` appends.
- Built-ins run inside the shell: `cd DIR`, `status` (print the last exit code), and `exit N`. They cannot be piped or redirected.
- A pipeline's status is its last program's status. A successful built-in sets 0.
- Write errors to the error stream: `not found: NAME` (127), `syntax error` (2), `cannot open: FILE` (1), `no such folder: DIR` (1). Blank lines do nothing. End of input exits with the last status.

## Sample tools

Write these small programs. They end lines with LF (line feed) only.

| Tool | Behaviour |
| :--- | :--- |
| `emit A B ...` | Print each argument on its own line |
| `show` / `upper` | Copy input / copy it in capitals |
| `count` | Print the number of input lines |
| `numbers N` / `first N` | Print 1 to N / copy the first N lines, then exit |
| `forever` | Print `y` until writing fails, then exit |
| `fail N` | Exit with code N |

## Build and check

Start the shell in a `play` folder that holds only `tools`.

1. Run `emit one "two words" three`: three lines, `one`, `two words`, `three`. Then run `fail 3` and `status`: `3`. `nosuch` then `status` gives `127`.
2. Run `emit "a|b" > out.txt`, `emit c >> out.txt`, `show < out.txt`: `a|b`, `c`. `show < none.txt` then `status` gives `1`.
3. Run `show < out.txt | upper`: `A|B`, `C`. `numbers 5 | first 2` gives `1`, `2`. `fail 3 | count` gives `0`, and `status` gives `0`. `emit x |` then `status` gives `2`.
4. `numbers 100000 | count` gives `100000`. `forever | first 3` gives three `y` lines and returns. Make folder `sub` by hand. Run `cd sub`, `emit here > f.txt`, `cd ..`, `show < sub/f.txt`: `here`. `cd missing` then `status` gives `1`. `exit 5` ends your shell with code 5.

## Hints

- Close the pipe ends your shell does not use. Otherwise a reader may wait forever.
- `cd` cannot be a separate program. Why?

## Extra challenge

Add `&` to run a command in the background and `wait` to wait for all of them.
