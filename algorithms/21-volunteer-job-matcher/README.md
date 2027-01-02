# 21. Volunteer Job Matcher

Build a tool that fills as many event jobs as possible with volunteers who can do them. When jobs stay empty, it shows the organiser why.

**Time:** about 10–15 hours

Before you start, you should know graphs (points joined by lines), depth-first or breadth-first search and recursion.

## What to build

- Each job has a number of places. Each volunteer takes at most one job, and only one they list.
- `match` fills the most places possible.
- `pin NAME JOB` fixes a volunteer to a job until `reset`. Print `not qualified` or `full` if it cannot be done.
- `why` starts at every unfilled place. It collects the people who can do that job, then the jobs those people currently hold, and repeats. Never include pinned people. Print those jobs, their unpinned places, those people and the shortage.
- Use augmenting paths: move already placed people along a chain so that one more place is filled. One search tries each job-to-person link at most once.

## Sample data

Places: cook 2, firstaid 1, setup 2, signs 1, drive 1, music 1, kids 2, stall 1, cleanup 1.

| Volunteer | Can do |
| :--- | :--- |
| Asha | setup, cook, firstaid |
| Ben | cook, firstaid |
| Chen | drive, music |
| Dina | setup, signs |
| Eli | setup |
| Fay | signs, stall |
| Gil | kids, stall |
| Hui | kids |
| Ira | cleanup, kids |
| Jo | stall, setup |
| Kit | |
| Lee | cleanup, signs |

## Build and check

1. Write a simple filler: people in table order take the first listed job with a free place. It places 9. Then write the slow version that tries every choice, including no job: 104976 choices, best 10.
2. Add augmenting paths. `match` fills 10 of 12 places, with at most 252 link tries (12 searches × 21 links). `why` shows cook, firstaid, drive and music: 5 places, only Asha, Ben and Chen, short 2.
3. `pin Asha setup`: `match` fills 9, and `why` shows the same four jobs, only Ben and Chen, short 3. `pin Eli cook` is `not qualified`. After `reset`, give Kit `music`: 11 places, and `why` shows only cook and firstaid, short 1. Also give Lee `firstaid`: all 12, and `why` shows nothing.
4. Generate 1000 one-place jobs and 1000 volunteers. Volunteer i, up to 999, can do job i then job i + 1; volunteer 1000 can do only job 1. The simple filler places 999. Your matcher places all 1000.

## Hints

- A person who is busy may still help, if their job can go to someone else.
- Step 4 has a very long chain. Can your search handle that depth?

## Extra challenge

Let volunteers rank their jobs, and among the fullest matchings choose the one with the most first choices.
