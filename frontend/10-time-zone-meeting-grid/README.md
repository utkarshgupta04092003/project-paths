# 10. Time Zone Meeting Grid

Build a grid that helps a team in different cities find a meeting time inside everyone's working day.

**Time:** about 12–16 hours

Before you start, you should know how to work with dates and times in code, build a table from data, and tell a UTC offset (hours ahead of or behind world standard time) from a time zone (a region's clock rules).

## What to build

- Let users pick a date and add cities to London, which stays selected. Ask for a date if it is empty or invalid.
- Show 30-minute rows for the whole London day, with each city's local time. Show its date when it differs.
- Start each city at 09:00–17:00, Monday to Friday, local time. The end time is outside working hours.
- Highlight rows where every selected city is working. List that time in London time, or show “No shared time”.
- Let users change hours in 30-minute steps. Reject an end not later than the start, and keep the old hours.
- Support keyboard use. At 360 pixels wide, let the grid scroll while London times stay visible.

## Sample cities

Offsets are for these 2026 dates.

| City (time zone name) | 12 January | 16 March | 30 March |
| :--- | ---: | ---: | ---: |
| London (`Europe/London`) | UTC+00:00 | UTC+00:00 | UTC+01:00 |
| New York (`America/New_York`) | UTC−05:00 | UTC−04:00 | UTC−04:00 |
| Kolkata (`Asia/Kolkata`) | UTC+05:30 | UTC+05:30 | UTC+05:30 |
| Sydney (`Australia/Sydney`) | UTC+11:00 | UTC+11:00 | UTC+11:00 |

## Build and check

1. Clear the date and check that the page asks for one. Pick 12 January 2026 and all four cities. The London 14:00 row should show New York 09:00, Kolkata 19:30, and Sydney 01:00 on 13 January.
2. Compare London and New York. The shared time should be 14:00–17:00 on 12 January, 13:00–17:00 on 16 March, and 14:00–17:00 on 30 March.
3. Compare London and Kolkata. Expect 09:00–11:30 on 12 January and 09:00–12:30 on 30 March. Add New York on 12 January, or compare only London and Sydney on 30 March. Both should show “No shared time”. So should London and New York on Saturday, 17 January.
4. On 29 March, when London clocks jump forward, check for 46 rows and no 01:00 or 01:30. On 25 October, check for 50 rows, with 01:00 and 01:30 twice. Using only the keyboard, try ending London's day at 08:00. It should be rejected. Change it to 16:00 and check that London alone shows 09:00–16:00 on 12 January. Check the grid at 360 pixels wide.

## Hints

- Use named time zones. Do not store one fixed offset for a city.
- Treat each row as one exact moment, then ask what each city's clock says.
- A London day is not always 24 hours long.

## Extra challenge

Let users copy a chosen start time as local dates and times for all selected cities.
