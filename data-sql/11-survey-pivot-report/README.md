# 11. Survey Pivot Report

Build a report of how many votes each club received for each activity.

**Time:** about 5–8 hours

Before you start, you should know GROUP BY and joins.

## What to build

- Use the latest vote by revision per voter and activity.
- Keep every club from the roster even if it received no valid vote.
- Report one column per requested activity.
- Count blank choices separately.

## Sample fixture

Roster: Art, Music, Science. Votes (voter, club, activity, rev): (A,Art,Paint,1),(A,Music,Paint,2),(B,Art,Sing,1),(C,Art,Paint,1),(D,blank,Sing,1). Activities: Paint and Sing.

Download the starter data from [clubs.csv](clubs.csv), [votes.csv](votes.csv).

## Build and check

1. Deduplicate the votes: four survive, and A belongs to Music for Paint.
2. Pivot the valid rows: Art has Paint=1, Sing=1; Music has 1,0; Science has 0,0.
3. Report blank choices: Sing has one blank and Paint has zero.
4. Request just Sing: the three club rows remain, with values 1,0,0.

## Hints

- Build the result around the club roster and filter revisions before counting.

## Extra challenge

Generate columns from a configuration file with validated activity names.
