# 15. Accessible Transit Companion

Build a bus arrivals screen, with made-up data, that works well with a screen reader and very large text. It helps a rider who cannot rely on small print or colour.

**Time:** about 12–16 hours

Before you start, you should know how to show lists, set text a screen reader hears (software that reads the screen aloud) and use system text sizes.

## What to build

- Choose stop Oak or Pine. Expected time is scheduled time plus delay. Hide arrivals expected before the current minute. Sort by expected time (cancelled ones by scheduled time), then route.
- Each row has one spoken label, for example `Route C1 to Harbour, in 12 minutes, delayed by 5 minutes`. Use `due now`, `1 minute` or `N minutes`, and end with `on time` or the delay. Cancelled rows say `Route D4 to Depot, cancelled, was due at 09:10`.
- Status is in words, not colour alone.
- **Refresh** loads the next data and makes one announcement: `Oak updated.` then, in new list order, each trip whose delay or cancellation changed, as `B2 to Museum, delayed by 2 minutes.` (or `on time.` or `cancelled.`). If none changed: `Oak updated. No changes.` Time passing announces nothing.
- Keep screen reader focus on the same trip after a refresh.
- At the largest text size, scroll; never cut off a route, destination, time or status.
- A test screen sets the clock and lists row labels and announcements.

## Sample data

Each trip keeps its ID. After data 2, further refreshes repeat it. Pine never changes.

| Trip, stop, route and destination | Scheduled | Data 1 | Data 2 |
| :--- | ---: | ---: | ---: |
| 1 Oak B2 Museum | 09:07 | on time | delayed 2 |
| 2 Oak C1 Harbour | 09:07 | delayed 5 | delayed 5 |
| 3 Oak D4 Depot | 09:10 | cancelled | delayed 3 |
| 4 Oak A7 Airport | 09:07 | on time | on time |
| 5 Oak B2 Museum | 09:00 | on time | on time |
| 6 Oak E5 Zoo | 08:59 | on time | on time |
| 7 Oak C1 Harbour | 09:30 | on time | cancelled |
| 8 Pine G6 School | 08:58 | delayed 4 | delayed 4 |
| 9 Pine F3 Market | 09:15 | on time | on time |
| 10 Pine C1 Harbour | 09:40 | cancelled | cancelled |

## Build and check

1. At 09:00, Oak lists trips 5, 4, 1, 3, 2, 7. Trip 5 is due now; 4 and 1 are in 7 minutes. Pine lists 8 (in 2 minutes), 9, 10.
2. Set 09:02 on Oak. Trip 5 disappears. Trips 4, 1, 2, 7 show 5, 5, 10, 28 minutes. No announcement is logged.
3. Focus trip 3 and refresh. The order is 4, 1, 2, 3, 7, and focus stays on trip 3. The announcement is: `Oak updated. B2 to Museum, delayed by 2 minutes. D4 to Depot, delayed by 3 minutes. C1 to Harbour, cancelled.` Refresh again: No changes.
4. Use the largest text on a small screen and reach everything. Then check focus order and labels with your platform's tools. Some simulators have no working screen reader, and an Android emulator may need TalkBack installed. If yours has none, check labels with the platform's accessibility inspection tool, and check that trip 3's row keeps the same ID after the step 3 refresh; hearing the focus stay is then optional. A real phone is optional.

## Hints

- Build labels from data with one function, and test it without the screen.
- Give rows stable IDs, not positions.

## Extra challenge

Let the rider pin a route and hear its changes first.
