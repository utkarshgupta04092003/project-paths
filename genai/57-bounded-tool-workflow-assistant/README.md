# 57. Bounded Tool Workflow Assistant

Build an assistant that answers event questions using two read-only tools, within strict limits. It helps visitors check a time and room size, even when a lookup fails.

**Time:** about 10–14 hours

Before you start, you should know how to run a loop in which a language model requests a function, your code runs it, and the result goes back. Any local or hosted model is fine.

## What to build

- Offer only `schedule(event)`, returning start time and room ID, and `capacity(room_id)`, returning a number.
- The model replies with either a tool request or a final answer: `start`, `capacity` (each may be null), and `message`.
- Run a request only if the tool and arguments are valid. A room ID must come from a schedule result in this question. Log rejected requests and tell the model why.
- On a temporary tool error, your code retries once. `not_found` is a result, so do not retry it.
- Allow at most five calls per question. Rejected requests and retries count. At the limit, stop and show the verified facts.
- Final values must match tool results. Code decides `fits` as `yes` when capacity is at least the group size, `no` when smaller, and `unknown` without a capacity.
- Show a missing value as "unverified". Build the facts on screen from tool results, not from the model's message.

## Sample data

| Event | Start | Room |
| :--- | ---: | ---: |
| Robot Demo | 10:00 | R1 |
| Paper Craft | 13:30 | R2 |
| Quiet Reading | 15:00 | R3 |

Room capacities: R1 holds 12, R2 holds 8. There is no record for R3.

Test with a fake model that replays scripted requests, then with a real model.

## Build and check

1. Ask when Robot Demo starts and whether its room fits ten people. Expect 10:00, capacity 12, `yes`, after two calls. Paper Craft gives 13:30, 8, `no`.
2. Add a switch that makes `capacity` fail. Ask about Robot Demo again. Expect three calls, 10:00, capacity unverified, and `unknown`. Turn the switch off.
3. Replay a request for `book_room`, then `capacity("R9")` before any lookup. Both are rejected and never run. Ask about Glass Blowing: expect `not_found` with no invented time or capacity. Ask about Quiet Reading: expect 15:00 and `unknown`.
4. Replay six `schedule` requests for Robot Demo. Expect five runs and then a stop. In a new question, replay a proper schedule and capacity lookup followed by a final capacity of 20. Check that it is rejected and 20 never appears.

## Hints

- Treat every model request as a suggestion until your code approves it.
- A fake model makes rare failures easy to repeat.

## Extra challenge

Let the user see the planned calls and approve each one before it runs.
