# 19. Museum Floor Map

Build a two-floor map that helps a museum visitor find exhibits, including by a route without stairs.

**Time:** about 15–20 hours

Before you start, you should know how to draw positioned shapes, store places and their connections, and find a shortest path.

## What to build

- Show one floor at a time. Choosing from an exhibit list opens its floor and marks it.
- Zoom from 100% to 300% in 50% steps, with Reset. Let users scroll around the enlarged map.
- Let users choose start and destination places. Highlight the shortest route across floors and list its places and total metres. For equal lengths, choose the one without stairs.
- A “Step-free” switch excludes stair links. If there is no route, say so and remove highlights.
- For matching start and destination, say “You are already there”. Replace old highlights when choices change.
- Save floor, zoom, route choices, and the switch across reloads.
- Controls must work with a keyboard. At 360 pixels wide, only the map may scroll sideways.

## Sample museum

Positions are across then down on 600 by 400 floor plans.

- Ground: Entrance (50,200), Hall (250,200), Shop (250,350), Stairs-G (450,100), Lift-G (450,300).
- Upstairs: Stairs-U (450,100), Lift-U (450,300), Gallery (250,200), Fossil Room (100,100), Clock Room (100,300).

All connections work both ways. Use these lengths, not screen distance.

| Connection | Metres |
| :--- | ---: |
| Entrance – Hall | 20 |
| Hall – Shop | 15 |
| Hall – Stairs-G | 25 |
| Hall – Lift-G | 30 |
| Stairs-G – Stairs-U (stairs) | 10 |
| Lift-G – Lift-U (lift) | 5 |
| Stairs-U – Gallery | 25 |
| Lift-U – Gallery | 30 |
| Gallery – Fossil Room | 18 |
| Gallery – Clock Room | 12 |

The exhibits are Fossil Room, Clock Room, and Shop.

## Build and check

1. Draw both floors. Choose Fossil Room; upstairs should open. Zoom to 300%, check that zoom-in is disabled, then reset.
2. From Entrance to Fossil Room, expect 98 m by stairs, highlighted on both floors. Turn on Step-free: expect 103 m by lift.
3. Remove the lift link from the data and reload. Expect no step-free route. Turn the switch off; the 98 m stair route returns.
4. Restore the lift link, change Hall – Lift-G to 25, and reload. Entrance to Fossil Room ties at 98 m, so use the lift. Shop to Clock Room should be 87 m by lift. Using only the keyboard, choose Shop twice and check the message. Check the page at 360 pixels wide.

## Hints

- Treat stairs and lifts as ordinary connections with an extra label.
- A shortest path has the smallest total length, not the fewest places.
- Zoom the plan and its highlights together.

## Extra challenge

Plan a route through several chosen exhibits.
