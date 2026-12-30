# 27. Conference Schedule Planner

Build a schedule where organizers move talks and attendees save the ones they want. It helps attendees notice when two chosen talks happen at once.

**Time:** about 18–26 hours

Before you start, you should know how to link users to saved items, keep open pages up to date, and stop two changes from taking the same place.

## What to build

- Show a one-day grid with two rooms, Hall A and Hall B, and one-hour slots at 10:00, 11:00, and 12:00.
- An organizer can move a talk to any empty room and slot. A move into an occupied one is rejected and changes nothing.
- A signed-in attendee can save or remove talks. Saving a talk again adds no copy.
- An attendee's plan lists saved talks by time, then title, with their rooms. Mark every saved talk that shares its start time with another as **Clash**.
- When a talk moves, it stays saved. Open schedules and plans update within 5 seconds.
- The server lets only organizers move talks and never allows two talks in one room and slot, even with simultaneous moves.
- Attendees see only their own plan. Talks and plans stay after a restart.

Use simple test accounts: Nadia (organizer), and Eli and Farid (attendees).

## Sample talks

| ID | Title | Room | Start |
| :--- | ---: | ---: | ---: |
| D1 | Design Basics | Hall A | 10:00 |
| W1 | Web Tools | Hall B | 10:00 |
| T1 | Testing Habits | Hall A | 12:00 |

## Build and check

Give each person a separate browser session (a window with its own sign-in).

1. Eli saves D1 and W1. Both show Clash. Saving D1 again still leaves two talks. Farid saves only W1, with no clash.
2. Keep Eli's plan open while Nadia moves W1 to Hall B at 11:00. Without a reload, Eli sees D1 at 10:00 and W1 at 11:00, with no clash. Farid sees the new time too.
3. Nadia tries moving T1 to Hall A at 10:00. It is rejected. She moves it to Hall B at 10:00. Eli saves T1: his plan lists Design Basics, Testing Habits, Web Tools, and only the first two clash. From Eli's session, send a request straight to the server (skipping the page) to move D1 to 12:00. It stays at 10:00.
4. In two sessions as Nadia, at the same moment, move D1 to Hall B at 12:00 in one and T1 there in the other. Exactly one succeeds. Eli's plan now has three talks and no clashes. Restart the server: the rooms, times, and saved talks remain.

## Hints

- Save the talk's ID in a plan, not a copy of its time.
- Clashes can be worked out whenever the plan is shown.
- Checking that a slot is empty may not be enough when two moves arrive together.

## Extra challenge

Let an attendee print their plan on one page, with any clashes still clear without color.
