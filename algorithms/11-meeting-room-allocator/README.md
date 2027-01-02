# 11. Meeting Room Allocator

Build a tool that gives meetings the fewest rooms, and picks the most meetings for a single room. It helps an office manager plan a busy day.

**Time:** about 6–9 hours

Before you start, you should know functions, lists, sorting with several keys and working with times as minutes.

## What to build

- Read `NAME START END` lines. Times are from 08:00 to 18:00. Report and skip lines with END not after START, a time outside the day, or a repeated name.
- A meeting uses its room from START up to END. So one ending at 10:00 and one starting at 10:00 can share it.
- `rooms`: use greedy choice (take the best-looking option and never undo it). Handle meetings by start, then end, then name. Give each the lowest-numbered free room.
- `peak`: sweep through start and end times in order, handling ends first at equal times. Print the most meetings at once and the first time this happens.
- `one`: consider meetings by end, then start, then name. Take each one that fits after the last taken.
- `gap G`: a room now needs G cleaning minutes after every meeting, for all commands.

## Sample meetings

```text
Allday 08:00 17:00    Goals 11:00 12:00
Budget 09:00 10:00    Hiring 11:00 11:15
Crew 09:00 09:30      Intro 11:30 13:00
Design 09:30 10:30    Joint 12:00 12:30
Email 10:00 11:00     Kickoff 12:30 13:30
Focus 10:30 11:30     Lunch 13:00 14:00
Retro 17:00 18:00     Oops 14:00 14:00
Early 07:30 08:30     Budget 15:00 16:00
```

Each line shows two meetings. Enter the whole left column first, then the right.

## Build and check

1. Load and run `peak`. Oops, Early and the second Budget are rejected, leaving 13. The peak is 4, at 11:00.
2. `rooms` uses 4. Room 1: Allday, Retro. Room 2: Crew, Design, Focus, Intro, Lunch. Room 3: Budget, Email, Hiring, Joint, Kickoff. Room 4: Goals.
3. `one` gives Crew, Design, Hiring, Joint, Kickoff, Retro. With `gap 15`, `peak` is 5 at 11:00, `rooms` uses 5, and `one` gives Crew, Email, Joint, Lunch, Retro.
4. Set `gap 0`. A slow search over all 8192 subsets also finds at most 6. Try other rules: "earliest start first" takes only 2. For X 14:00–15:00, Y 14:45–15:15, Z 15:00–16:00 alone, "shortest first" takes 1, but `one` takes 2. Finally, for every minute `m` from 0 to 590, make a 10-minute meeting starting `m` minutes after 08:00. `rooms` uses 10 and `one` takes 60, testing each meeting against the last taken end at most once.

## Hints

- A cleaning gap behaves like making each meeting end later.
- Keep the time rules in one function, so all commands agree.

## Extra challenge

Give each meeting a value, and find the most valuable set for one room.
