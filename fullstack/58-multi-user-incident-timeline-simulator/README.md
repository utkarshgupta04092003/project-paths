# 58. Multi-User Incident Timeline Simulator

Build a live timeline for a made-up service outage, ending in a report. It helps a practice team agree on what happened, when, and who recorded it.

**Time:** about 35–50 hours

Before you start, you should know how to send live updates, sort by time, keep edit history, and check user roles.

## What to build

- Responders add events with a time it happened, type (Report, Update, Action, or Check), and text. A Check also has Pass or Fail. Missing fields and future times are rejected.
- Also store the author and time entered. Sort by time happened; ties use entry order.
- Other open pages update within 2 seconds. A returning viewer loads the full current timeline without duplicates.
- A responder can correct an event's time or text with a required reason. Keep old values. Reject a correction based on an outdated version of the event.
- Only the lead can close, and only when the latest Check by time happened is Pass. After closing, no events or corrections are accepted.
- The report shows the earliest Report time, that passing Check's time, minutes between them, the ordered events, and every correction.
- The server enforces all rules. Everything, including closed state, survives restarts.

Use simple test accounts: Kim (lead and responder), Jay (responder), and Uma (read-only viewer). Add a demo clock that Kim can move forward; start on 2027-06-01 at 10:15.

## Sample events

| Time happened | Added by | Type | Text |
| :--- | ---: | ---: | ---: |
| 10:02 | Jay | Report | Search returns no results. |
| 10:10 | Kim | Update | Investigating the search index. |
| 10:20 | Jay | Action | Rebuilt the search index. |
| 10:25 | Jay | Check: Fail | New items are still missing. |
| 10:35 | Kim | Check: Pass | Search shows all test items. |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. At 10:15, Jay and Kim submit the first two events together. Uma sees 10:02, then 10:10. An event timed 10:30 is rejected.
2. At 10:30, add the Action and failed Check. Jay corrects the Action to 10:08: "Started earlier". It moves before the 10:10 Update, and history shows 10:20. Closing is rejected. Jay and Kim both open the Update for correction. Kim saves "Search index looks empty." with reason "Clearer". Jay's later save is rejected.
3. Disconnect Uma. At 10:40, add the passing Check. Reconnect Uma: five events, in time order. From Jay's session, send a close request straight to the server (skipping the page): rejected. Send a new event from Uma's session the same way: rejected.
4. Kim closes. The report shows start 10:02, recovery 10:35, duration 33 minutes, five events, and two corrections. Adding another event is rejected. Restart and check again.

## Hints

- "When it happened" and "when we learned it" answer different questions.
- Build the live view and report from the same event data.

## Extra challenge

Make a printable report whose summary lines link to their source events.
