# 40. Live Sensor Data Viewer

Build a live temperature chart that helps a greenhouse keeper watch new readings and notice missing ones.

**Time:** about 12–16 hours

Before you start, you should know how to run a repeating timer, keep a list of records, draw a line chart, and save a setting in the browser.

## What to build

- Simulate readings containing a time in whole seconds and a temperature. Start empty, in Manual mode. “Next event” advances once. Auto mode advances once per second, continuing the same sequence.
- Keep the newest 300 readings. Ignore a repeated time. “Resend last” tests this.
- Plot the last 30 or 60 seconds, counted back from the newest time. Start at 60 and save the choice. Do not draw a line across a missing second.
- Show stored count, newest reading, and minimum, maximum and average for the chosen period. Show the average with two decimals. With no data, show “No readings”.
- “Send burst” delivers the next 100 readings together. Controls must stay usable.
- “Pause view” freezes the chart and values while collection continues. Show how many new readings arrived. “Resume” catches up at once.
- “Reset” clears readings, restarts the sequence, returns to Manual and resumes the view.
- Support keyboard use. At 360 pixels wide, the page must not scroll sideways.

## Sample stream

The temperature at time `t` is `20 + (the remainder of t divided by 10)` °C.

| Event | Sends |
| :--- | ---: |
| 1–4 | times 1–4 |
| 5 | nothing |
| 6–10 | times 6–10 |
| 11 | a burst: times 11–110 |
| Later events | the next one time |

“Send burst” sends the 100 times after the newest one. After event 11, this begins at 111.

## Build and check

1. Press Next ten times. Expect 9 stored, newest time 10 at 20 °C, average 24.44, and a gap at time 5.
2. Press Next once more. Expect 109 stored and newest time 110 at 20 °C. The 60-second view holds times 51–110: minimum 20, maximum 29, average 24.50. “Resend last” changes nothing. Choose 30 seconds: times 81–110, same three figures. Choose 60 again.
3. Pause the view and press Next three times. It should show 3 new while still displaying time 110. Resume: newest is 113 at 23 °C, with 112 stored.
4. Using only the keyboard, send two bursts. Expect 300 stored, oldest time 14, and newest 313 at 23 °C. Choose 30, reload, and check for “No readings” with 30 still selected. Start Auto, then pause, resume and reset while it runs. Check at 360 pixels wide.

## Hints

- Keep collecting and drawing as separate steps.
- Draw once after a burst, not once per reading.
- Start a new line segment whenever times are not neighbours.

## Extra challenge

Add a download of the readings shown in the current period.
