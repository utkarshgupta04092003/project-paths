# 17. Encrypted Local Notes

Build a private notebook that keeps notes unreadable on disk and notices tampering. It helps someone whose files might be copied or changed.

**Time:** about 11–15 hours

Before you start, you should know file reading and writing, command-line programs and the basic idea of encryption keys.

Use only made-up notes in a disposable folder. Use a vetted cryptography library. Never invent your own encryption or key handling method.

## What to build

- `init`, `add`, `list`, `read`, `edit`, `delete` and `passwd` commands. Passphrases are 12–64 characters.
- Titles are 1–40 characters, text 1–500. IDs start at 1, count upward and are never reused.
- Make a random data key to encrypt notes. Protect (wrap) that key with another key derived from the passphrase by a slow function such as Argon2id or scrypt.
- Use authenticated encryption (it hides data and detects changes). Each note's title and text are encrypted, bound to its ID and version number, so they cannot be moved elsewhere.
- Keep an encrypted index of live IDs, current versions and the next ID. `edit` raises the version.
- `passwd` rewraps the data key; note records stay unchanged.
- A wrong passphrase prints `cannot open` and exits 1. A changed, moved, old or missing note record also gives `cannot open`; other notes remain readable. `list` shows ID and title, or `ID cannot open`.
- Replace files safely, so a stopped write does not destroy the old copy.

## Sample notes

Passphrase: `copper-meadow-lantern-6`.

| ID | Title | Text |
| :--- | ---: | ---: |
| 1 | Garden | plant beans in April |
| 2 | Boat | paper boat folds |
| 3 | Stone | river stone weighs 2 kg |
| 4 | Shed | spare tag is blue |
| 5 | Tea | two spoons, four minutes |
| 6 | Tea | two spoons, four minutes |
| 7 | Menu | café, दाल, 🍋 |
| 8 | Long | the letter x, 500 times |
| 9 | Tiny | a |
| 10 | Trip | leave at 07:00 |

## Build and check

1. Create the notebook and add all ten. An 11-character passphrase at `init` and a 501-letter text are rejected; neither creates anything. After restart, all texts read back exactly.
2. Search every file for `Garden`, `beans`, `paper boat` and the passphrase: nothing. The stored encrypted bytes for notes 5 and 6 differ. A wrong passphrase reads nothing.
3. Work on a fresh copy of the folder for each attack. Change one encrypted byte of note 2: `list` shows `2 cannot open` and nine titles. Swap the contents of records 3 and 4: both fail, note 1 reads. Save record 1, edit its text to `plant peas in May`, then put the old contents back into the current record: note 1 fails.
4. On the original folder, change the passphrase to `silver-harbor-violin-2`. The old one fails; the new one reads all ten. Note records are byte-for-byte unchanged. Delete note 10 and add a note: its ID is 11.

## Hints

- Let the library create each nonce (a number used once) and check each record.
- Write the new note version before pointing the index to it.

## Extra challenge

Explain what happens if someone restores the whole old folder, and design a defense.
