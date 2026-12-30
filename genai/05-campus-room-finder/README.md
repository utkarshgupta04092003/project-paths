# 05. Campus Room Finder

Build a chat tool that answers questions about free study rooms. The model asks your app for room data before it answers.

**Time:** about 6–9 hours

Before you start, you should know how to call a language model, check its output, and read records from a small data source.

## What to build

- Give the model one read-only tool called Room Search. It takes a date, start time, end time, group size, and an optional projector choice.
- Let the model ask a follow-up when required details are missing. Check its requested values before running the search. Require a valid date, an end time after the start time, and a positive whole group size.
- Search a local timetable for rooms that fit the group, match the projector choice when requested, and are free for the entire time. Treat a slot ending at 11:00 as free for a new booking that starts at 11:00.
- Show matches using only the facts returned by the search. If there are no matches, say so. If the search fails, explain that availability could not be checked.
- Show which filters were used so the student can check that the tool understood the question.

## Sample timetable

Times are local campus time on June 12, 2026. All other times that day are free.

| Room | Seats | Projector | Busy |
| --- | ---: | --- | --- |
| Cedar | 4 | No | 10:00–11:00 |
| Maple | 8 | Yes | 09:00–10:00 |
| Pine | 12 | Yes | 10:30–12:00 |

## Build and check

1. Ask for a room for six people with a projector from 10:00 to 11:00 on June 12, 2026. Check for Maple only. Pine overlaps the request and Cedar does not fit.
2. Ask “Find a room tomorrow” without giving a time or group size. Check that the app asks for those details before searching.
3. Ask for a room for 20 people at a valid time. Check that no room is suggested. Try an end time earlier than the start time and check that the app asks for a correction.
4. Make the search fail during a valid request. Check that it reports the failure. Restore the search and retry.

## Hints

- Let the model turn the question into search values. Let your app do the time and capacity checks.
- A sample set of tool inputs and results makes it easier to test the search separately from the chat.

## Extra challenge

Remember the last successful date and time range within the chat. Check that “What if we have eight people?” runs a new search for eight people in that same range.
