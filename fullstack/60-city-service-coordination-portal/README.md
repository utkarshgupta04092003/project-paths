# 60. City Service Coordination Portal

Build a portal where residents report problems and road and park teams handle them, even from disconnected devices. It helps residents follow progress while staff coordinate private details.

**Time:** about 50–70 hours

Before you start, you should know how to enforce record-level permissions, queue browser changes offline, and resolve conflicts on a server.

## What to build

- Residents submit a category (Road or Park), title, location, and description; all are required. They see only their reports, public status, and public notes.
- A dispatcher assigns a team and one of its workers, and may reassign unfinished reports. Workers see only their assigned jobs. Each assignment gets a number: 1, then 2, and so on.
- Status goes New, Assigned, In progress, Done. Only the assigned worker advances the last two steps and may add internal and public notes. Reassignment keeps the status.
- An **Offline** switch queues updates across reloads. Each has a unique ID and assignment number. Repeated IDs have no effect.
- On sync, apply an update with the current assignment number. Otherwise hold the whole update as **Needs review**, hidden from the resident.
- The dispatcher accepts a held update once (applying status and notes) or rejects it (keeping history). The server enforces every rule; data survives restarts.

Use simple test accounts: Ria and Sam (residents), Dee (dispatcher), Rob and Remy (Roads), and Paz (Parks).

## Sample reports

Submit in order.

| Report | Resident | Category and title | Location | Description |
| :--- | ---: | ---: | ---: | ---: |
| R1 | Ria | Road: Pothole | Oak Street | Deep hole by the curb. |
| R2 | Sam | Park: Broken swing | Mill Park | One chain has snapped. |
| R3 | Ria | Park: Fallen branch | River Walk | Branch blocks the path. |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Submit all three; a blank location is rejected. Assign R1 to Roads/Rob and R2 and R3 to Parks/Paz. Choosing Paz for Roads is rejected. Rob sees only R1; Ria sees R1 and R3 as Assigned. Request R1 from Sam's session straight from the server (skipping the page): refused.
2. Rob goes Offline and sets R1 In progress, with internal note "Bring filler." and public note "Crew is on site." Reload: one update waits. Reconnect. Dee sees both notes; Ria sees only the public one, including in page data. Resend that update: no duplicates.
3. Rob goes Offline and marks R1 Done with public note "Hole filled." Dee reassigns it to Remy. Rob reconnects. The update needs review; R1 stays In progress, Ria cannot see the new note, and Rob no longer sees the job.
4. Send an acceptance from Rob's session straight to the server: rejected. In two sessions as Dee, accept at the same moment. It applies once: Ria sees Done and "Hole filled." once. Reassigning R1 is rejected. A direct update to R1 from Paz is rejected. Restart and check R1's history and status.

## Hints

- Keep internal and public information separate before sending it to a browser.
- Record which assignment a worker saw when making each update.

## Extra challenge

Show time spent in each status by team, using a clock your tests can control.
