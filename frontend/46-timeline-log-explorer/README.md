# 46. Timeline Log Explorer

Build a log explorer that helps a support worker find busy periods in one day of events and zoom in without losing their place.

**Time:** about 18–24 hours

Before you start, you should know how to group and search large lists, draw a simple timeline or bar chart, and save settings in the browser.

## What to build

- Let users choose a range with start and end times in hours and minutes. The start is included and the end is not. Allow 24:00 as an end. Reject a missing time or an end not later than the start, keeping the old view.
- Show the range's total and a count for each event type.
- For ranges over one hour, group by clock hour. For ranges over 10 minutes up to one hour, group by minute. At 10 minutes or less, list each event by time. Count only events inside the range. Show empty groups as 0, and “No events” when the whole range is empty.
- Let users select one listed event. Keep it selected while zooming. Mark its group, or say it is outside the view and offer to jump there.
- Search by full event ID, ignoring case. A match offers a jump to the 10-minute block containing it, such as 09:00–09:10, and selects it. A missing ID changes nothing.
- Save range and selection across reloads. Support keyboard use and fit 360 pixels wide.

## Sample events

Generate 20,000 events for one day, with no time zone conversion. IDs run from `E00001` to `E20000`. The first is at 00:00:00, and each later one is 4 seconds after the last. Types repeat `login`, `upload`, `error`, `logout`.

## Build and check

1. Show 00:00–24:00. Expect 20,000 events, 5,000 of each type. Hours 00 to 21 have 900 each, hour 22 has 200, and hour 23 has 0. Choose 09:00–10:00: 900 events, 225 per type, in 60 groups of 15.
2. Choose 09:00–09:10. Expect 150 events, E08101 to E08250. Select E08101. Show the full day and check that hour 09 is marked. Choose 10:00–11:00 and check the outside-view message.
3. Search `e12345` and jump. Expect 13:40–13:50, 150 events, with E12345 selected at 13:42:56. Reload and check. Search `E20001`: report no match and keep the view.
4. Choose 23:00–24:00 for “No events”. Choose 09:00–09:30: login 113, upload 113, error 112, logout 112. Try ending before 09:00 and expect rejection. Using only the keyboard at 360 pixels wide, search for and jump to E00001.

## Hints

- Counting events is separate from drawing them. A group needs only one shape or row.
- Keep the selected event's ID apart from what is currently on screen.
- Times stored as seconds since midnight are easy to compare.

## Extra challenge

Compare two ranges of equal length side by side, using the same vertical scale.
