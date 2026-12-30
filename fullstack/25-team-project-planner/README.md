# 25. Team Project Planner

Build a planner that shows the same tasks on a board and a timeline. It helps a team see when a date change upsets work that depends on it.

**Time:** about 20–28 hours

Before you start, you should know how to calculate dates, follow links between records, and keep open pages up to date.

## What to build

- An editor creates tasks with a title, start date, and length of 1 or more whole days, and can edit them later. End date = start + length − 1. Weekends count.
- The board groups tasks into **To do**, **Doing**, and **Done** (new tasks start in To do). The timeline draws each from start to end. Moving on the board changes status only. Moving on the timeline changes the start and keeps the length.
- A task can depend on others (need them finished first). Flag it **Too early** when it starts on or before the end of any task it needs. Never move dates automatically.
- Reject repeated links, self-links, and links that make a loop. Name the loop.
- Saved changes appear in other sessions within 5 seconds.
- Each task has a version number that rises with every change. The server rejects a change made from an old version.
- Only editors can change anything. Everything stays after a restart.

Use simple test accounts: Kim and Luis (editors), and Ivy (viewer).

## Sample tasks

| Task | Needs | Start | Days |
| :--- | ---: | ---: | ---: |
| Outline | None | 2027-04-05 | 3 |
| Draft | Outline | 2027-04-08 | 4 |
| Review | Draft | 2027-04-12 | 2 |

## Build and check

Give each person a separate browser session (a window with its own sign-in).

1. As Kim, add the tasks and links. In both views, the end dates are April 7, 11, and 13. Nothing is flagged, and Luis sees the same.
2. Kim moves Draft to April 10 on the timeline. It now ends April 13, and Review is Too early on both of Luis's views without a reload. Kim moves Review to April 14. It ends April 15, and the flag clears.
3. Try making Outline need Review. It is rejected, naming the loop: Outline needs Review, Review needs Draft, Draft needs Outline. Both original links remain. From Ivy's session, send a request straight to the server (skipping the page) to move Outline. Nothing changes.
4. Note Draft's version in Luis's session. Kim changes its length to 5 days: it ends April 14, so Review is flagged. From Luis's session, directly send a move of Draft to April 20 using the noted version. It is rejected. Luis moves Outline to Done on the board; its dates stay the same. Restart the server and check that status, dates, and flag remain.

## Hints

- Store start and length. Calculate the end and the flag.
- Before saving a link, check whether the needed task already leads back.
- Both views should read the same task records.

## Extra challenge

Highlight the chain of dependent tasks that controls the project's finish date.
