# 01. Task Management API

Build an HTTP API that another app can use to add, view, change, and delete tasks. Keep tasks saved when the server restarts.

**Time:** about 4–6 hours

Before you start, you should know how to send an HTTP request and read basic JSON.

## What to build

Give every task its own ID. The server creates the ID when it saves the task. A task also has a title and a status. The title must be text with at least one character other than whitespace. Use `pending` for new tasks and `done` for finished tasks.

| Action | Request | Expected result |
| --- | --- | --- |
| Add a task | `POST /tasks` with a title | `201` and the saved task |
| List tasks | `GET /tasks` | `200` and a JSON list of tasks |
| List finished tasks | `GET /tasks?status=done` | `200` and a JSON list of finished tasks |
| View one task | `GET /tasks/{id}` | `200` and the task |
| Edit a task | `PATCH /tasks/{id}` with a title, a status, or both | `200` and the updated task |
| Delete a task | `DELETE /tasks/{id}` | `204` with no response body |

Return `400` and explain the problem if a title, status, or status filter is invalid. Also return `400` if an edit sends neither a title nor a status. Return `404` when an otherwise valid request uses a task ID that does not exist. Keep the saved task as it was if an edit fails.

## Build and check

1. Add, list, and view tasks. Start with an empty list. Add “Read chapter 3” and “Submit assignment.” Check that each has its own ID and a status of `pending`. Use either ID to view that task.
2. Edit, filter, and delete tasks. Mark “Read chapter 3” as `done` and check that it is the only task in the finished list. Delete “Submit assignment” and check that asking for its ID returns `404`.
3. Check bad input. Try a title made only of spaces. Then try an edit with a valid new title and an invalid status. Check for `400` and make sure both saved fields keep their old values.
4. Restart the server. Check that “Read chapter 3” is still marked `done` and “Submit assignment” is still gone.

## Hints

- Write down the task fields and which ones each request can change.
- Check every part of an edit before saving any changes.
- Use any HTTP client to send requests while you build.

## Extra challenge

Return the task list in pages. Explain what happens when someone asks for a page after the last one.
