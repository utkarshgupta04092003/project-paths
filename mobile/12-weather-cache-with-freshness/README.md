# 12. Weather Cache with Freshness

Build a phone app that shows saved forecasts and says honestly how old they are. It helps someone on a weak connection avoid trusting yesterday's weather.

**Time:** about 10–14 hours

Before you start, you should know how to work with results that arrive later (asynchronous code), save data on the phone and calculate time differences.

## What to build

- Show three made-up cities: Amber, Birch and Cedar. A **cache** (a saved copy of earlier results) keeps each city's last good temperature, its issue time (when the forecast was made) and the time it arrived.
- Age is counted from arrival. Under 30 minutes is **Fresh**. From 30 minutes to under 6 hours is **Stale**. At 6 hours or more, show **Too old** and hide the temperature.
- Opening a city requests a new forecast only if it is not Fresh or has none. **Refresh** always requests one. A city never has two requests waiting at once. While waiting, show **Loading** beside any saved value.
- A reply fails if it is offline, timed out, not a number, or issued earlier than the saved one. A failure keeps the saved value and shows **Update failed**. With nothing saved, show **No forecast yet** and **Retry**.
- Use a fake weather service inside the app that gives each city its scripted replies in order. When a city has no reply left, it answers offline. A **held** reply waits until you press **Release**.
- A test screen sets the app's clock and counts requests. Forecasts, clock, request count and script position survive a restart.

## Sample replies

Set the clock to 09:00.

| City and reply | Result | Issued |
| :--- | ---: | ---: |
| Amber 1 | 18 °C | 08:55 |
| Amber 2 | timeout | — |
| Amber 3 | 21 °C | 09:35 |
| Amber 4 | `warm` | 09:38 |
| Amber 5 | 19 °C | 09:20 |
| Birch 1 | offline | — |
| Birch 2 | 7 °C | 08:50 |
| Cedar 1 (held) | 30 °C | 09:30 |

## Build and check

1. Open Birch: **No forecast yet**, **Retry**, no temperature. Open Amber: 18 °C, Fresh. Open Birch again: it has nothing saved, so it requests by itself and shows 7 °C. The request count is 3.
2. At 09:29 open Amber: Fresh, and the count stays 3. Leave, set 09:30 and open it again: it requests by itself, times out, and shows 18 °C, Stale, Update failed. The count is 4.
3. Set 09:40 and press Refresh: 21 °C, Fresh. Press it again: still 21 °C, Fresh, with Update failed. Press once more: the same. The count is 7. Force-close and reopen, then open Amber: 21 °C, Fresh, no new request.
4. Open Cedar: Loading, no temperature. Press Refresh twice, leave and open it again. The count is only 8. Release: 30 °C. Leave, set 15:39 and open Cedar: 30 °C, Stale, Update failed, count 9. Leave, set 15:40 and open it: Too old, no temperature, count 10.

Optional: swap the fake service for a real free one, and switch the emulator's network off.

## Hints

- Keep "what is saved" separate from "what the last request did".
- Work out the label each time you draw it. Do not save the word "Fresh".

## Extra challenge

Let the user pin a city to the top and refresh pinned cities when the app opens.
