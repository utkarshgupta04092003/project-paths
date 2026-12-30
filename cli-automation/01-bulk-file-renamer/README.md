# 01. Bulk File Renamer

Build a command-line tool that renames many files at once. It helps people tidy photos and documents without renaming them one by one.

**Time:** about 4–8 hours

Before you start, you should know how to use variables, loops and lists, read command-line arguments (the words typed after the program name), and list the files in a folder.

## What to build

- `renamer FOLDER --replace OLD NEW` replaces every exact, case-sensitive match of `OLD`. `renamer FOLDER --prefix TEXT` adds text to the front. Use one of the two per run.
- Change only files directly inside the folder. Skip folders and names starting with a dot. `--replace` leaves the extension (the last dot and what follows) alone.
- Without `--apply`, only preview: print `old -> new` for each name that would change, sorted by old name in character-code order (capitals before small letters). End with `N files to rename`. With `--apply`, rename, print the same lines, and end with `N files renamed`.
- A conflict is a new name that matches any existing name or another new name, ignoring letter case, or that starts with a dot. Print `Conflict: NAME` for each, change nothing, and exit with code 1.
- A missing folder prints `Error: folder not found: NAME`. That, a missing option, or `/` or `\` in the new text exits with code 2. Otherwise exit with 0. An exit code is the number a program returns when it ends.

## Sample folder

Create this by hand or with a script. Put each file's original name inside it as its text. `IMG old` is an empty folder.

```text
practice/
  IMG notes.txt
  IMG old/
  IMG trip 1.jpg
  IMG trip 2.jpg
  holiday trip 1.jpg
  report.txt
```

## Build and check

See the exit code with `echo $?` (most shells) or `$LASTEXITCODE` (PowerShell).

1. Preview `renamer practice --replace IMG photo`. Expect these lines, exit code 0, and no changes:

   ```text
   IMG notes.txt -> photo notes.txt
   IMG trip 1.jpg -> photo trip 1.jpg
   IMG trip 2.jpg -> photo trip 2.jpg
   3 files to rename
   ```

2. Run `renamer practice --replace IMG holiday --apply`. Expect `Conflict: holiday trip 1.jpg`, exit code 1, and all names unchanged.
3. Run step 1 with `--apply`. It ends with `3 files renamed`. `IMG old` keeps its name, and `photo notes.txt` still contains `IMG notes.txt`. Run it again: `0 files renamed`.
4. Run `renamer practice --prefix 2030- --apply`. Five files are renamed, including `2030-report.txt`. Then `renamer missing --prefix a` and `renamer practice` with no option both exit with code 2.

## Hints

- Build the whole list of old and new names before renaming anything.
- Let preview and apply use that same list.

## Extra challenge

Add `--number`, which renames files of one extension to `001`, `002` and so on, with the same preview and conflict rules.
