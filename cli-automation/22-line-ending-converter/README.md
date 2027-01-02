# 22. Line Ending Converter

Build a tool that reports and fixes line endings (the bytes that finish each line) in a whole folder. It helps teams whose files are edited on different systems.

**Time:** about 4–6 hours

Before you start, you should know how to read and write a file as raw bytes and walk through folders. CR is byte `0D`, and LF is byte `0A`.

## What to build

- `eol check --to lf FOLDER` and `eol convert --to lf FOLDER`; `--to crlf` works too. CR followed by LF is one CRLF ending. A CR or LF on its own is also one ending.
- A file containing byte `00` is `binary` and is never changed. In other files, change only ending bytes. Never add or remove a final ending.
- Print `PATH: crlf=N lf=N cr=N STATUS` for each file, with the counts found before any change. `STATUS` is `clean`, `would change` or `changed`. For binary files print `PATH: binary`. Sort by path in character-code order, using `/`.
- End with `N would change, N clean, N binary` (`changed` for `convert`).
- Skip folders named `.git`, links, and names ending `.eoltmp`.
- Do not rewrite a clean file. To change one, write `NAME.eoltmp` beside it (replacing any old one), keep its permissions, then rename it over the original. `--crash` exits with 5 after writing the first temporary file, before the rename.
- Exit with 0 on success, 1 if `check` finds files to change, 2 for bad usage, and 3 if a file cannot be read or written.

## Sample folder

Create `demo/` with a script, not a text editor. `\r` means CR, `\n` means LF, and `\xHH` is one byte in hexadecimal.

| File | Bytes |
| :--- | ---: |
| `a.txt` | `a\r\nb\nc` |
| `b.txt` | `one\ntwo\n` |
| `bom.txt` | `\xEF\xBB\xBFhi\r\n` |
| `c.txt` | `x\r\ny\r\n` |
| `empty.txt` | (nothing) |
| `latin.txt` | `caf\xE9\r\n` |
| `mac.txt` | `p\rq\r` |
| `mixed.txt` | `m\r\r\nn\n\r` |
| `pic.bin` | `P\x00\r\n` |
| `sub/d.txt` | `end\r` |
| `sub/one.txt` | `no newline` |
| `sub/wide.txt` | `\xFF\xFEh\x00\n\x00` |
| `.git/config` | `k\r\n` |

## Build and check

1. `check --to lf demo` lists 12 files and ends `7 would change, 3 clean, 2 binary`, with exit code 1. It includes `mixed.txt: crlf=1 lf=1 cr=2 would change`.
2. `check --to crlf demo` ends `5 would change, 5 clean, 2 binary`. The files to change are `a.txt`, `b.txt`, `mac.txt`, `mixed.txt` and `sub/d.txt`.
3. `convert --to lf demo` changes 7 files. `a.txt` is 5 bytes, `mixed.txt` is `m\n\nn\n\n`, and `latin.txt` still holds byte `E9`. A second run ends `0 changed, 10 clean, 2 binary` and leaves every modification time alone. `.git/config` is untouched.
4. `convert --to crlf demo` ends `8 changed, 2 clean, 2 binary`; `a.txt` is 7 bytes. Recreate the folder and add `--crash` to a conversion to LF: exit code 5, and `a.txt` keeps its original 6 bytes. A normal run then ends `7 changed, 3 clean, 2 binary` and leaves no `.eoltmp` file.

## Hints

- Write one function that splits bytes into pieces of text and endings.
- Do not decode the file as text. Some files are not valid UTF-8.

## Extra challenge

Read a settings file that chooses LF or CRLF by file name pattern.
