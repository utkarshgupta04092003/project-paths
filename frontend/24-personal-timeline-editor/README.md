# 24. Personal Timeline Editor

Build a timeline that helps a student plan dated events, move them, and view them by week, month, or year.

**Time:** about 10–14 hours

Before you start, you should know how to work with calendar dates in code, group a list, handle key presses, and save data in the browser.

## What to build

- Let users add, edit, and delete events. Each has a title of 1 to 60 characters and a date typed as `YYYY-MM-DD`, from 2000 to 2100. Reject blank titles and impossible dates, explain why, and keep the old event.
- Show events by date. For the same date, order by title, ignoring letter case, then by the order added.
- Offer Week, Month, and Year views. Group events under headings and show only groups that have events. Weeks start on Monday and are labelled with that Monday's full date.
- With an event focused (selected for typing), Left and Right move it one day. Shift plus an arrow moves it seven days. Stop at the date limits. Keep focus on the event, even when it changes group.
- Save events and the chosen view across reloads. With no events, show “No events yet”.
- Make all controls work with a keyboard. At 360 pixels wide, nothing should scroll sideways.

## Sample events

Load these on the first visit only, in this order.

| Title | Date |
| :--- | ---: |
| Final review | 2026-07-01 |
| First class | 2026-06-01 |
| Lab visit | 2026-06-07 |
| Mid-term | 2026-06-08 |
| New plan | 2027-01-01 |
| Year party | 2026-12-31 |

## Build and check

1. In Month view, June 2026 should hold three events, and July 2026, December 2026, and January 2027 one each. In Week view, expect 1 June (First class, Lab visit), 8 June (Mid-term), 29 June (Final review), and 28 December (Year party, New plan). Year view should show five events in 2026 and one in 2027.
2. In Week view, focus Final review and press Left. It becomes 30 June and stays under 29 June. Press Shift+Left, then Shift+Right, and check that it returns to 30 June. Press Right on Lab visit. It should move to the 8 June group, before Mid-term. Month view should now have no July group.
3. Edit Lab visit with date `2026-02-30`, then `30-06-2026`, then a blank title. All should be rejected and it should stay on 2026-06-08. Add `art day` on 2026-06-08. In Week view, that group should read art day, Lab visit, Mid-term.
4. Choose Year view and reload. It should stay selected, with six events in 2026 and one in 2027. Using only the keyboard, delete every event. Reload and check for “No events yet”. View the page at 360 pixels wide.

## Hints

- A date here has no clock time. Check that time zones cannot shift it to another day.
- Store events once. Build each view's groups from that list.
- A week can belong to two years.

## Extra challenge

Let users drag an event onto another group, while keeping the keyboard controls.
