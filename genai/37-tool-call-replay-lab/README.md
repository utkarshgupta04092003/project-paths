# 37. Tool Call Replay Lab

Build a timetable assistant that records its tool calls (a model asking your code to run a function) and replays them later. It helps developers repeat a fault without touching the live tool.

**Time:** about 9–12 hours

Before you start, you should know how to write a small lookup function, set a time limit on it, save records to a file, and ask a language model for named fields. Any local or hosted model is fine.

## What to build

- Offer one read-only tool, `lookup_class(room, time)`. It returns `ok` with a class name or null, or `invalid_time`. Times are 24-hour `HH:MM`. A class includes its start time, not its end.
- Ask the model for a `lookup_class` request, copying the time as written, or `no_tool`. Reject other tool names and extra arguments.
- After `ok`, ask for `answer` and `class`; the class must equal the tool result. For `invalid_time`, `timeout` (over 2 seconds), or `no_tool`, show your own fixed message.
- Record the case ID, question, model replies, arguments, tool result, and shown answer. Never overwrite a recorded case.
- **App replay** uses saved replies and results, with no model or tool. **Model replay** calls a model but supplies saved results for matching arguments.
- A missing saved result gives `no_recorded_result`. Neither replay calls the real tool.
- If a model reply fails a check, retry once, then stop that case with an error.

## Sample timetable and cases

| Room | Start | End | Class |
| :--- | ---: | ---: | ---: |
| Lab 1 | 09:00 | 10:00 | Biology |
| Lab 2 | 09:00 | 10:00 | Art |

| Case | Question |
| :--- | :--- |
| K1 | What is in Lab 1 at 09:30? |
| K2 | What is in Lab 1 at 10:00? |
| K3 | What is in Lab 2 at 25:00? |
| K4 | What is in Lab 2 at 09:00? (force a 5-second delay) |
| K5 | Who teaches Biology? |

## Build and check

1. Record all five and count real tool calls. Expect: Biology, no class, `invalid_time`, `timeout`, and `no_tool` (teachers are not in the data). The count is 4.
2. Restart, reset the count to 0, and run app replay. All shown answers match the records, and the count stays 0.
3. On a copy of the records, remove K2's tool result. Replay it: expect `no_recorded_result`, while K1 still works. The count stays 0.
4. Change Biology to Chemistry in the live timetable. App replay of K1 still shows Biology. Then feed your validator a `delete_booking` request and a K1 answer with class Chemistry. Both are rejected.

## Hints

- Give the app one tool interface with a live version and a recorded version.
- Save data as it arrived, before formatting it for display.

## Extra challenge

Model-replay the same cases with two models and report which tool names and arguments differ.
