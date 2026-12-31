# 19. Preview Per Change

Build a controller that gives every proposed code change its own running copy of an app, then cleans it up. It helps reviewers try a change before it is accepted.

**Time:** about 14–20 hours

Before you start, you should know how to start and stop processes or containers, route web requests and save state to disk.

## What to build

- Read events from a CSV file, one at a time. Each preview is served at `/pr/<change>/` through one router, with its own data folder.
- At most 3 previews run. Others wait, first come first served. An update to a waiting change keeps its place.
- Skip a repeated event ID, or a revision not higher than the highest seen for that open change.
- A new revision must become ready (within 10 seconds) before traffic moves. A `-bad` revision never does: keep the old one. A bad first revision marks the change `failed` and uses no place.
- On `tick` only, expire previews idle for 60 minutes or more. Activity is a preview starting, a `visit` event, or an update that is not skipped, even if it fails. Your own web requests, and restoring previews after a controller restart, do not count. Expiry keeps data; a later update starts it again, or queues it.
- `close` removes route, process and data. Closing an unknown or closed change does nothing.
- Waiting, expired or failed changes return 503 with their state; closed or unknown ones 404.
- On restart, restore running previews and remove processes and folders that belong to none.

## Sample app and events

`/version` returns the change and revision. `GET` and `PUT /note` read and save one line in the data folder.

```text
id,minute,type,change,revision
e01,0,open,7,r1
e02,1,open,9,r3
e03,2,open,12,r1
e04,3,open,15,r1
e05,4,open,18,r2
e06,5,update,15,r2
e07,10,update,7,r2
e07,10,update,7,r2
e08,12,update,9,r2
e09,20,visit,9,
e10,30,update,12,r2-bad
e11,40,close,7,
e12,41,close,7,
e13,45,close,18,
e14,50,open,21,r1
e15,80,tick,,
e16,89,tick,,
e17,90,tick,,
e18,95,update,9,r4
e19,96,update,12,r3
e20,100,close,15,
e21,200,tick,,
e22,201,open,30,r1-bad
e23,202,open,7,r5
```

## Build and check

1. Replay to e06: 7, 9 and 12 run; 15 (r2) and 18 wait. `/pr/15/version` gives 503, `/pr/99/version` 404. Save a note on 7 and on 9.
2. Replay to e10: 7 shows r2 with its note; 9 stays r3; 12 stays r1 with a failed update. Three previews run.
3. Replay to e14: 7 and 18 give 404, 15 runs r2 and 21 waits. Stop the controller, kill 9's preview and add a stray data folder. Restart: 9, 12 and 15 run, 9's note remains and the stray folder is gone.
4. e15 expires 9 and starts 21. e16 changes nothing. e17 expires 12. e18 starts 9 at r4 with its note; e19 queues 12; e20 starts 12 at r3. e21 leaves nothing running. e22 gives `failed`. e23 starts 7 at r5 with an empty note.

## Hints

- Compare what should run with what really runs.
- Name everything from the change number, so cleanup can find it.

## Extra challenge

Trigger the events from a hook (a script run on an event) in a local version-control repository.
