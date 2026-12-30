# 50. Fault-Tolerant File Processing Service

Build a service that adds up numbers from a batch of files, survives crashes, and sets bad files aside. It helps an office clerk finish a batch without starting over.

**Time:** about 14–20 hours

Before you start, you should know how to run a background worker (a separate process), save its progress safely, and stop and restart it on purpose.

## What to build

- `POST /batches` takes `files`, a list of 1–20 items with a unique, non-empty `name` and `text`. Return `202` (accepted for later work) with `id`, or `400` for bad input.
- One worker handles batches oldest first and files in listed order. Each non-empty line must be a whole number, possibly negative. The result is the line `count` and `sum`.
- `GET /batches/{id}` returns `200` with `status` (`queued`, `processing`, `completed`, or `completed_with_errors`) and `files`, or `404`. Each file has `name`, `status` (`pending`, `processing`, `done`, or `review`), `attempts`, `count`, `sum`, `error`, and `line`. Unused values are `null`.
- Save `attempts` before each try. Retry a failed file at once, up to 3 tries in total, then mark it `review`. A bad line gives `error` `bad_line` and its line number.
- On restart, retry a file left `processing`. If it already used 3 tries, mark it `review` with `interrupted`. Never redo a `done` file.
- `GET /review` returns `200` with `items`, each with `batchId` and `name`, in batch and file order.
- Keep all data after restarts.

## Test controls

Add saved settings for a delay per file, failing the next N tries of a named file (`forced_failure`), and exiting the worker whenever it tries a named file.

## Sample files

| Name | Lines |
| :--- | ---: |
| `a.txt` | `10`, `20`, `30` |
| `b.txt` | `5`, `5`, `5`, `5` |
| `broken.txt` | `7`, `seven` |
| `c.txt` | `100`, `-40` |

## Build and check

1. Accept a batch. With the worker stopped, send all four in table order. Get `202`; the batch is `queued`, all files `pending` with 0 attempts. An empty list and two files named `a.txt` each get `400`.
2. Crash midway. Set a 10-second delay, start the worker, and kill it while `b.txt` is processing. `a.txt` is done (3, 60). Restart. The results are: `a.txt` 1 attempt; `b.txt` done (4, 20), 2 attempts; `broken.txt` in review, 3 attempts, line 2; `c.txt` done (2, 60), 1 attempt.
3. Force failures. Remove the delay. Fail `a.txt` 3 times and `c.txt` twice, then send the four again. `a.txt` is in review with `forced_failure`, `b.txt` is done on try 1, and `c.txt` is done on try 3. `/review` lists first-batch `broken.txt`, then second-batch `a.txt` and `broken.txt`.
4. Stop a crash loop. Set exit for `b.txt` and send only `b.txt` and `c.txt`. Restart the worker after each exit. It exits three times. On the fourth start, `b.txt` goes to review with `interrupted`, `c.txt` finishes, and the batch is `completed_with_errors`. Restart everything and check that all three reports remain.

## Hints

- A crash gives your code no chance to record it. Save what you need beforehand.
- Save a file's result and its `done` status together.

## Extra challenge

Let a reviewer upload a replacement for one file in review and retry only that file.
