# 09. Offline Inspection App

Build a phone app for safety checklists that works without a connection and sends results later. It helps an inspector keep every result, even in a basement with no signal.

**Time:** about 22–30 hours

Before you start, you should know how to save records and photos on a phone, send data to a small web server, read status codes, and handle failed or slow requests.

## What to build

- Start an inspection by entering a site name and answering every checklist item Pass, Fail or N/A (does not apply). A Fail needs a note of at least 5 characters after trimming. Each may have up to 3 photos.
- Score = passes ÷ (passes + fails), as a percent rounded half up. If both are zero, show **No score**.
- Drafts save each change. Submitting makes a record read-only, with state **Waiting**. Confirmed delivery makes it **Sent**.
- Give each inspection a unique ID on the phone. Send it with its photos using `PUT /inspections/{id}` to a server you run locally. A new ID returns `201`; a repeat returns `200` and adds no copy. Keep server data after restart.
- Send oldest submissions first, one at a time. Sync on **Sync now** and when connection returns while the app is open. Stop at the first failure or after 10 seconds without a reply.
- The server has a list of saved records and photo counts, a log of requests, a switch that returns `500` without saving, and a one-time switch that saves but drops the reply.
- Camera denial still allows notes and submission.

## Sample inspections

Checklist items: (1) Exit sign lit, (2) Extinguisher present, (3) Exit path clear, (4) Alarm button works, (5) First aid box stocked.

| Site | Answers 1–5 | Fail notes | Photos |
| :--- | ---: | ---: | ---: |
| North Hall | P, P, F, P, N/A | Boxes block door | 1 on item 3 |
| Library | P, F, P, N/A, N/A | Pin missing | 0 |
| Workshop | N/A, N/A, N/A, N/A, N/A | — | 0 |

## Build and check

1. Turn connection off. Enter North Hall, using the note `bad` at first. Submission is refused. Force-close; the draft remains. Correct the note. Enter all three without submitting. Scores are 75%, 67% and No score.
2. Submit in table order. All are Waiting and the server has none. Restart the app; all remain.
3. Turn the `500` switch on, reconnect and press Sync. All remain Waiting, the server has none, and Library was not attempted. Turn it off and turn drop-reply on. Sync: the server has North Hall, but the phone still shows three Waiting.
4. Sync again. North Hall returns `200`, the others `201`. The phone shows three Sent and the server exactly three, with one photo. Send North Hall again directly: `200`, still three. Restart the server and check. Check rotation, large text and screen-reader labels.

## Hints

- Create the ID before the first attempt and never change it.
- Mark Sent only after reading a successful reply.
- Prevent two sync runs from working at once. An emulator may need a special address to reach your computer.

## Extra challenge

Export a Sent inspection as a printable report.
