# 04. Weekly Planner

Build a weekly calendar for someone to plan study sessions and activities on one device.

**Time:** about 6–10 hours

Before you start, you should know how to read form values and show a list that changes when the user makes an edit.

## What to build

- Show one week from Monday to Sunday. Let users move between weeks and return to the current week.
- Let users add, edit, and remove an event. Store its title, date, start time, and end time.
- Require a title and an end time later than the start time. Keep each event within one day.
- Reject overlapping events on the same day. One event can start exactly when another ends.
- Save events in the browser across reloads. Make it possible to use the calendar and event form without a mouse.

## Sample events

| Date | Event | Start | End |
| --- | --- | --- | --- |
| 2026-06-01 | Study group | 09:00 | 10:00 |
| 2026-06-01 | Lab prep | 10:00 | 11:00 |
| 2026-06-08 | Project review | 14:00 | 15:00 |

## Build and check

1. Add the sample events. The week of June 1 shows two events. The next week shows Project review.
2. Try adding an event on June 1 from 09:30 to 10:30. Check that the planner reports a conflict and that both existing events stay in place.
3. Try moving Lab prep to 08:30–09:30. Check that it stays at 10:00 when the edit fails. Then move it to 11:00–12:00 and check that the new time is saved.
4. Reload the page. Find the updated event and remove it using only the keyboard. Reload again and check that it is gone.

## Hints

- Compare events only when they share a date. When editing, skip the event being edited.
- Use local dates for the calendar. Check week navigation across the end of a month.

## Extra challenge

Add a simple list view for small screens using the same saved events.
