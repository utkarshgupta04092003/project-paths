# 20. Cross-Platform CLI Release

Package a small command tool and build its installer, with safe upgrades and removal. It helps others use your program on Windows, macOS or Linux.

**Time:** about 14–20 hours

Before you start, you should know how your language runs programs, how `PATH` finds commands, how to create zip files, and how to hash them (make a fingerprint).

## What to build

- A tool `notes`: `--version` prints `notes VERSION`; its commands print their names, and `list` also prints `theme: VALUE` from `NOTES_HOME/settings.txt`. `NOTES_HOME` is an environment variable naming your settings folder.
- `notes complete [WORD]` prints matching commands, leaving out `complete` itself, sorted, one per line. Add Tab completion for one shell using it.
- A build command makes `notes-V.zip` and a `.sha256` file. The installer reads the version from the zip's name.
- `inst install ZIP --prefix DIR`, `inst rollback --prefix DIR` and `inst uninstall --prefix DIR`. Put each version in its own folder and a launcher in `DIR/bin`: `notes` with LF endings and run permission, or `notes.cmd` on Windows.
- Verify the checksum and reject archive paths that leave their folder. Unpack completely before switching. `--fail` stops just before switching.
- Versions compare number by number: 1.10 is newer than 1.2. Refuse older ones; the same one changes nothing. Keep only the current and previous versions. Rollback swaps them, or refuses if there is no previous one.
- Uninstall removes only files it installed, never settings.
- Exit with 0 on success; 1 for refusal or `not installed`; 2 for bad usage; 3 for `--fail`. Unknown `notes` commands exit with 2.

## Sample releases

`settings.txt` holds `theme=light`, in a folder outside your test prefix `p`.

| Version | Commands besides `complete` |
| :--- | ---: |
| 1.0 | `list`, `export` |
| 1.2 | `list`, `export`, `status` |
| 1.10 | `list`, `export`, `status`, `search` |

## Build and check

Run the launcher by its path inside `p/bin`.

1. Install 1.0: `installed 1.0`. Check `notes 1.0`; `complete e` gives `export`; `complete` gives `export`, `list`; `complete s` prints nothing; `status` exits with 2.
2. Install 1.10: `upgraded 1.0 -> 1.10`. `complete s` gives `search`, `status`. Installing 1.2 prints `refused: 1.2 is older than 1.10`; 1.10 prints `already installed 1.10`. `list` still shows `theme: light`.
3. Roll back: `rolled back to 1.0`. Install 1.2: only 1.0 and 1.2 remain. A 1.10 zip with one byte changed prints `refused: checksum mismatch`. The good zip with `--fail` leaves version 1.2.
4. A `notes-2.0.zip` containing `../evil.txt`, with a matching checksum, prints `refused: unsafe path` and creates nothing. Add `p/bin/mine.txt`, then uninstall: `removed notes`. The launcher is gone; `mine.txt` and settings remain. Uninstall again: exit code 1.

## Hints

- Record which version is current, previous, and which files are yours.
- Avoid symbolic links; Windows may require extra permission.

## Extra challenge

Run all checks automatically on two operating systems.
