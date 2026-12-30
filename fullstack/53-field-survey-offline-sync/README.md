# 53. Field Survey Offline Sync

Build a survey app that works on two disconnected devices and combines their answers later. It helps field teams avoid losing or silently overwriting each other's work.

**Time:** about 35–50 hours

Before you start, you should know how to save data in the browser, send changes to a server, and give records unique IDs.

## What to build

- A record has a site name (required), tree count (whole number, 0 or more), condition (Good, Fair, or Poor), and optional note.
- An in-app **Offline** switch stops all syncing. Collectors can still add and edit. Waiting changes and the switch position survive a reload.
- Show the number waiting. A new record counts as one; each edited answer counts as one. Editing an answer again keeps only its latest value.
- Each answer has a version, starting at 1. Sync first sends waiting changes, with the version each started from, then downloads updates.
- If that version is current, apply the change and add 1. If it is old but the values match, do nothing. If they differ, keep the current value and mark a **Conflict** showing both.
- A reviewer resolves a conflict by choosing either value. This creates a new version, even when keeping the current value.
- The server ignores a repeated change ID and allows only reviewers to resolve conflicts.

Use simple test accounts: Nia and Omar (collectors) and Rae (reviewer). Use separate browser profiles as their devices.

## Sample records

| Record | Site | Trees | Condition | Note |
| :--- | ---: | ---: | ---: | ---: |
| S1 | Mill Park | 12 | Good | (empty) |
| S2 | North Yard | 5 | Fair | Gate locked |
| S3 | River Walk | 8 | Good | (empty) |

## Build and check

1. Sync both devices, then switch both Offline. Nia sets S1 trees to 14 and S2 condition to Poor, and adds S4: School Lane, 3, Good. Omar sets S1 trees to 15 and S3 note to "Bench broken", and adds S5: East Lot, 0, Fair. A tree count of -1 is rejected. Each device shows 3 waiting, even after reload.
2. Reconnect Nia, then Omar. Sync Nia again. There are five records with all non-shared changes. S1 trees remains 14 and shows one conflict offering 15.
3. From Omar's session, send a request straight to the server (skipping the page) to resolve it. It is rejected. In two sessions as Rae, choose 15 in one and 14 in the other at the same moment. Exactly one succeeds. S1 trees has that value at version 3. Sync both devices: they show it and no conflict.
4. Switch both Offline and set S2 condition to Good on each. Sync Nia, then Omar. S2 is Good at version 3, with no conflict. Send Omar's earlier S1 change again with its original ID. Nothing changes. Restart the server and sync: all five records remain.

## Hints

- Version each answer, not the whole record.
- Remove a waiting change only after you know the server received it.

## Extra challenge

Make the page itself open and reload with the network fully disconnected.
