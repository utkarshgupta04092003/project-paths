# 41. Live Event Operations Board

Build a schedule board for a fair that updates open screens as plans change. It helps staff act on current times, even after losing their connection.

**Time:** about 30–40 hours

Before you start, you should know how to check user roles on a server, push updates to open pages (for example, with WebSockets, a two-way connection), and handle a dropped connection.

## What to build

- A coordinator can add, edit, and cancel items with a title, start time, place, and optional staff note. Blank titles, blank places, and invalid times are rejected. Cancelled items stay, marked **Cancelled**.
- Items are listed by start time, then title. Staff see notes. A public page needs no sign-in and never receives notes, even hidden in page data or live updates.
- The board has a **version**: a number that starts at 0 and rises by 1 for each saved change. Saving without changing anything adds no version.
- Every connected screen shows a change and the new version within 2 seconds, without a reload.
- A disconnected screen says **Offline**. On reconnect it loads the full current schedule, even if it missed several changes. Give staff screens a test Disconnect and Reconnect button.
- The server lets only the coordinator edit. It rejects a save if that item changed after the form was opened.
- Items and the version survive a server restart, and open screens reconnect by themselves.

Use test accounts for Priya (coordinator), and Omar and Lee (staff).

## Sample schedule

| Item | Start | Place | Staff note |
| :--- | ---: | ---: | :--- |
| Setup | 09:00 | Main hall | Spare key is with Omar |
| Doors | 10:00 | Front gate | Gate code 4812 |
| Raffle | 12:00 | Stage | (none) |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. As Priya, add the three items. The board is at version 3. Omar and Lee see all three with notes. The public page shows them without notes, and its network data contains neither "Spare key" nor "4812".
2. Priya moves Doors to 10:30. Staff and public screens show 10:30 and version 4 within 2 seconds. A blank title is rejected, and the version stays 4.
3. Lee disconnects. Priya moves Raffle to 10:30, then cancels Setup. Omar sees version 6, while Lee shows Offline at version 4. Lee reconnects and sees version 6: Setup (Cancelled), Doors 10:30, Raffle 10:30. Restart the server. All screens return to the same list.
4. Priya opens the Doors edit form in two windows. In the first, she changes the place to Side gate (version 7). In the second, she changes the time to 10:45. It is rejected, so Doors remains 10:30 at Side gate. From Omar's session, send an edit straight to the server (skipping the page). It is rejected, and the version stays 7.

## Hints

- How can a screen tell that it has missed something?
- Decide what the public may receive before you send it.

## Extra challenge

Let staff acknowledge the latest version, and show Priya who has not yet done so.
