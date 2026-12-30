# 14. Service Request Tracker

Build a tracker where residents report problems and help desk staff record progress. It helps residents see what is happening without asking again, and helps staff see what is still waiting.

**Time:** about 16–22 hours

Before you start, you should know how to save related records, check the signed-in user's role on the server, and show a list and a detail page.

## What to build

- A resident can file a request with a title, room, and description. None may be blank. It starts as **Open**.
- The server numbers saved requests SR-1, SR-2, and so on. A refused request gets no number.
- Staff move a request from Open to **In progress**, then to **Resolved**. No step can be skipped, repeated, or reversed. Resolving needs a note.
- Each request has a timeline showing every status, its date, who set it, and any note. Old entries are never changed.
- Residents see only their own requests. Staff see all, and can show only those with a chosen status. An empty list says so.
- Staff can set the app's demo date, used to date new entries.
- The server enforces these rules, even for simultaneous changes. Everything, including the demo date, stays after a reload or restart.

Use simple test accounts: Rina and Omar (residents), and Hal and Gita (staff).

## Sample requests

| Title | Room | Description | Filed by |
| :--- | ---: | :--- | ---: |
| Broken light | Room 14 | The light by the window stays off. | Rina |
| Stuck window | Room 2 | The window will not close. | Omar |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Hal sets the date to 2027-06-01. Rina tries a request with a blank room and is refused. She files Broken light, then Omar files Stuck window. They are SR-1 and SR-2. Rina sees only SR-1, Open. Hal sees both.
2. From Rina's session, send requests straight to the server (skipping the page) to set SR-1 to Resolved and to read SR-2. Both are refused. Hal tries to move SR-1 straight to Resolved and is refused. He marks it In progress.
3. Hal sets the date to 2027-06-03. Gita tries to resolve SR-1 without a note and is refused. She adds "Replaced the bulb." Rina reloads. Her timeline shows: Open, 2027-06-01, Rina; In progress, 2027-06-01, Hal; Resolved, 2027-06-03, Gita, with the note. Restart the server and check again.
4. Hal and Gita each open SR-2 and mark it In progress at the same moment. Exactly one succeeds. The other sees that the request has changed. SR-2's timeline has two entries, Open and In progress. Filtering by Open shows an empty list. Filtering by Resolved shows only SR-1.

## Hints

- Should the current status be saved, worked out from the timeline, or both? What keeps them in agreement?
- A page can show a status that is already old.

## Extra challenge

Let a resident reopen their own Resolved request with a reason, and keep the whole timeline.
