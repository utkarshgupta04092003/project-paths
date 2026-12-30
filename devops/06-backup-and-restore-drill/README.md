# 06. Backup and Restore Drill

Build backup and restore commands for a small notes app, then practise losing its data. A backup only helps its owner if it can be restored.

**Time:** about 10–15 hours

Before you start, you should know how to store records and files, copy folders in code, and use a checksum (a short fingerprint that changes when a file changes).

## What to build

- The app keeps notes and attached files in a data folder you can set. `POST /notes` (`title`, `body`) returns 201 with `id`: 1, 2, 3 and so on. An ID is never reused within one data folder's history. A restore also restores the saved next ID, so an ID given out after that backup can appear again. An empty title gets 400. `PUT /notes/{id}/file` and `DELETE /notes/{id}` return 204. Deleting removes the file too. Unknown IDs get 404. `GET /notes` and `GET /notes/{id}/file` return 200.
- `backup --time <stamp>` writes a plain folder outside the data folder, with a list of note count, files, sizes and checksums. It also saves the next ID.
- During a backup, reads work but writes get 503.
- Keep the newest 3 completed backups. Delete older ones only after a new one succeeds. A failed backup is never listed, and writes resume.
- `list` and `verify` show and check backups.
- `restore` accepts only an empty or new folder. It verifies first, and writes nothing if a check fails.
- Test options: `--pause 10` waits 10 seconds mid-backup; `--fail` stops after copying, before completion.

## Sample data

| Note | Body | Attached file |
| :--- | ---: | ---: |
| 1 Alpha | first | 1,000 letters `A` |
| 2 Beta | second | 2,000 letters `B` |
| 3 Gamma | third | none |

## Build and check

Stamps below are times on 2026-03-01.

1. Create the data and back up at 0900. It lists 3 notes and 2 files of 1,000 and 2,000 bytes. Verify passes.
2. Add note 4, Delta. Delete note 1. Back up at 1000: 3 notes and 1 file.
3. Add note 5, Echo. Stop the app and delete the data folder. Restore 1000 and start the app: notes 2, 3 and 4 exist, file 2 matches, and Echo is lost. Add Foxtrot: it gets ID 5. Restore 0900 elsewhere: notes 1–3 and both files return. Restoring into that filled folder is refused. Write down how long recovery took.
4. Using the 1000 restore with Foxtrot, back up at 1100: 4 notes, 1 file. Run 1200 with `--fail`: the list shows 0900, 1000, 1100. Re-upload file 2 and get 204. Back up at 1300: the list shows 1000, 1100, 1300. Change one byte of the stored file in 1000. Verify names it, and restore writes nothing. Run 1400 with `--pause 10`; a new note during the pause gets 503, while listing works. Afterwards the list shows 1100, 1300, 1400.

## Hints

- How will the app and the backup command know about each other?
- Make "completed" the very last thing a backup records.

## Extra challenge

Add a scheduled backup that reports when the newest completed one is older than a chosen limit.
