# 07. Folder Organizer with Undo

Build a tool that sorts loose files into folders by type and can put them back. It helps people clean a downloads folder without fear of losing anything.

**Time:** about 14–20 hours

Before you start, you should know how to move files without overwriting, save structured data, handle errors, and plan actions before doing them.

## What to build

- `organize FOLDER` previews; adding `--apply` moves. Extensions, ignoring case, choose the folder: `jpg png` to `images`, `pdf txt` to `documents`, `mp3` to `audio`, everything else to `other`. Skip subfolders and dot names.
- Never overwrite. If the name is taken, try `name (1).ext`, then `(2)`, and so on.
- Print `old -> new` sorted by name in character-code order, then `N files to move` or `N files moved`.
- Keep a journal (a saved list of moves) in `FOLDER/.organize-journal.json`. Record each move before doing it. A run that moves nothing records nothing.
- `organize undo FOLDER [--apply]` reverses the latest run still in the journal. Print `current -> original` in the original order. If the current file is missing, print `skip current: not found`; if the original name is taken, print `skip current: original already exists`. Skipped entries stay. A recorded move that never happened is dropped silently.
- End undo with `N files to restore, K skipped` or `N files restored, K skipped`, or print `Nothing to undo`. Remove folders that run created once empty.
- `--fail-after N` stops after `N` moves with exit code 3, to imitate a crash. Exit with 1 if undo skipped anything, 2 for bad input, otherwise 0.

## Sample folder

Put each file's path inside it as text, except `documents/essay.txt`, which contains `old essay`.

```text
inbox/
  .secret
  README
  beach.JPG
  cat.png
  data.xyz
  documents/essay.txt
  essay.txt
  invoice.pdf
  song.mp3
```

Keep a spare copy of `inbox` for step 4.

## Build and check

1. Preview `organize inbox`. It lists `README`, `beach.JPG`, `cat.png`, `data.xyz`, `essay.txt`, `invoice.pdf`, `song.mp3`, then `7 files to move`. The essay goes to `documents/essay (1).txt`. Nothing changes.
2. Apply: `7 files moved`. Apply again: `0 files moved`. `.secret` stays, and the old essay is unchanged.
3. Create a new top-level `cat.png` and delete `audio/song.mp3`. Run `organize undo inbox --apply`: 5 restored, 2 skipped, exit code 1. `audio` and `other` are removed; `images` and `documents` remain. Delete the new `cat.png` and undo again: 1 restored, 1 skipped, and `images` is removed.
4. On a fresh copy, run `organize inbox --apply --fail-after 3`. `README`, `beach.JPG` and `cat.png` have moved. Undo with `--apply`: `3 files restored, 0 skipped`, and, apart from the journal, the tree matches the sample. Undo again: `Nothing to undo`.

## Hints

- Make one move plan and use it for preview and apply.
- After a crash, compare the journal with what is really on disk.

## Extra challenge

Read the extension-to-folder rules from a settings file.
