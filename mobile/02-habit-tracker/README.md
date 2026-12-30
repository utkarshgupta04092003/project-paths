# 02. Habit Tracker

Build a phone app for marking daily habits and seeing streaks (days done in a row). It helps a person notice whether a small routine is sticking.

**Time:** about 6–10 hours

Before you start, you should know how to show a list, move between screens, save records on the device, and add days to a calendar date.

## What to build

- Add and delete daily habits. A name has 1 to 40 characters after trimming spaces. Reject a name already used, ignoring letter case. Ask before deleting a habit and its history.
- Each habit shows the last 14 days, including today. Tap a day to mark it done and tap again to undo it. Days before the habit was added can be marked. Future days are not shown.
- The current streak counts done days in a row ending today. If today is not done yet, it ends yesterday. If neither is done, it is 0. The best streak is the longest run among the days now marked done.
- The list shows habits not done today first, then done ones. Each group is in A–Z order, ignoring case.
- Add a test setting that fixes the app's "today" to a chosen date until you turn it off. Without it, a new day starts at local midnight, even if the app was left open.
- History survives closing the app and rotating the phone.
- Do not show "done" by colour alone. A screen reader (software that reads the screen aloud) reads the habit, date and state of each day.

## Sample history

Set the test date to 10 March 2027, then add these habits.

| Habit | Done on these days in March |
| :--- | ---: |
| Walk | 7, 8 |
| Stretch | 5, 6, 7, 10 |
| Read | 1, 2, 3, 4, 6, 8, 9 |

## Build and check

1. Add the three habits with no days marked. The order is Read, Stretch, Walk. Try adding ` read ` and an empty name. Both are refused.
2. Mark the sample days. The order is Read, Walk, Stretch. Current and best streaks are: Read 2 and 4, Walk 0 and 2, Stretch 1 and 3.
3. Mark Read for 10 March. Its current streak is 3, and the order is Walk, Read, Stretch. Undo it, so the streak is 2 again. Mark Read for 5 March. Its best streak becomes 6 and its current streak stays 2. Undo that, so the best is 4.
4. Force-close and reopen the app. All marks remain. Change the test date to 11 March. The order is Read, Stretch, Walk. Read shows 0 and 4, Stretch 1 and 3, and Walk 0 and 2. Rotate the phone and use the screen reader on one of Read's days. If your simulator has no working screen reader, check the labels with the platform's accessibility inspection tool instead.

## Hints

- Save the dates that were done. Work out both streaks from them instead of saving streak numbers.
- A calendar date has no time of day. Keeping it that way avoids time zone surprises.
- Ask one part of your code for "today", so the test date works everywhere.

## Extra challenge

Let a habit repeat only on chosen weekdays, and do not break its streak on the other days.
