# 18. Photo Contest Gallery

Build a contest site that collects photos, lets a judge score them privately, and then publishes the results. It helps a school club run a fair contest.

**Time:** about 22–30 hours

Before you start, you should know how to upload and show images, save related records, and limit what each role can read.

## What to build

- An organiser moves one contest from **Collecting** to **Judging** to **Published**, never backward.
- While Collecting, each entrant can submit one entry: a title and a JPEG or PNG image of at most 2,000,000 bytes. Check the file's contents, not only its name.
- While Judging, the organiser assigns entries to judges. Judges see only assigned entries, without entrant names, and give or change a whole score from 1 to 10.
- Publishing needs every entry to have a score. Scores are then fixed.
- Order results by score, highest first. Equal scores share a place, listed by title A to Z; the next place is skipped.
- The server keeps scores and other people's entries private until publishing, including image addresses. The public gallery is empty before then.
- Entries, scores, and the contest state stay after a reload or restart.

Use simple test accounts: Olu (organiser), Kim and Lin (judges), and Asha, Ben, Chen, and Dina (entrants).

## Sample entries

Draw these, or use photos you took that show no people.

| Entrant | Title | File and size |
| :--- | ---: | ---: |
| Asha | Sunrise | `sunrise.jpg`, 1200×800 |
| Ben | Old Bicycle | `bicycle.png`, 800×1200 |
| Chen | Red Kite | `kite.jpg`, 600×600 |

Also make `fake.jpg` (a text file renamed) and `big.jpg` (any 2,000,001 bytes).

## Build and check

Give each person their own browser session (a window with a separate sign-in). Keep one more signed out.

1. Asha tries `fake.jpg`, `big.jpg`, and a blank title; all are refused. In two sessions as Asha, submit Sunrise at the same moment. One entry is saved. Ben and Chen submit. Asha sees only hers, and the gallery is empty.
2. Olu starts Judging and assigns all three to Kim. Dina's entry is refused. From Lin's session, send a score straight to the server (skipping the page). It is refused. Kim's scores 0 and 11 are refused. Kim gives Sunrise 8 and Old Bicycle 8. Olu cannot publish yet. From Asha's session, request Ben's image address. It is refused.
3. Kim gives Red Kite 6, then changes it to 9. Olu publishes. Results are: 1st Red Kite, 9; 2nd Old Bicycle, 8; 2nd Sunrise, 8.
4. From Kim's session, send a score of 10 for Sunrise straight to the server. It is refused. Restart the server. The signed-out gallery shows the same order, with images and entrant names.

## Hints

- List what each role may receive in each contest state.
- Hiding a picture on the page does not protect its address.

## Extra challenge

Give each entry two judges, rank by average score, and block publishing until both have scored.
