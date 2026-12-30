# 51. Publication Workflow With History

Build a publishing desk where articles are written, approved, released on schedule, and rolled back. It helps a small editorial team know exactly what readers saw and who allowed it.

**Time:** about 30–40 hours

Before you start, you should know how to store versions of a record, check roles on the server, and run an action when a set time arrives.

## What to build

- An author creates and edits articles. Each changed save makes a numbered revision (r1, r2, …). A blank title or body is rejected, and saving without a change makes none. A save based on an older revision than the newest is rejected.
- The author submits the newest revision. A reviewer approves it, or returns it with a required note. Approval covers only that revision.
- A publisher schedules an approved revision for a later time. An article has at most one pending schedule, which the publisher can cancel. Newer drafts do not change it.
- At the scheduled time or after, a signed-out reader sees that revision. Each schedule releases exactly once, even after a restart.
- The publisher can roll back to any earlier released revision except the one now showing. This adds a release entry and deletes nothing.
- The release history shows each revision, time, and publisher. The server enforces all roles and rules.

Use simple test accounts: Ana (author), Raj (reviewer), and Pia (publisher). Add a demo clock that Pia can move forward. All times use it.

## Sample article

The title is always **Pool hours**. Start the clock at 2027-04-01 08:00.

| Revision | Body |
| :--- | :--- |
| r1 | The pool opens at 09:00. |
| r2 | The pool opens at 08:00. |
| r3 | The pool opens at 07:00. |
| r4 | The pool opens at 06:00. |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Ana saves and submits r1. Raj approves it. Pia schedules it for 2027-04-01 12:00. At 11:59 a reader sees no article. At 12:00 the reader sees r1. Move to 12:05 and restart: history has one release, timed 12:00.
2. Ana saves r2. Readers still see r1. Pia cannot schedule r2. Ana submits it. Raj cannot return it with a blank note, then approves it. Pia schedules it for 2027-04-02 09:00. Ana saves r3. Move to that time: readers see r2, not r3.
3. Open two sessions as Ana, both editing r3. Save the r4 body in the first. In the second, save "The pool opens at 10:00." It is rejected as out of date. From Ana's session, send a request straight to the server (skipping the page) to approve r4. It is rejected, and readers still see r2.
4. Pia rolls back to r1. A rollback to r3 is rejected because it was never released. Restart. Readers see r1. History shows r1 at 2027-04-01 12:00, r2 at 2027-04-02 09:00, then r1 again (rollback) at 2027-04-02 09:00.

## Hints

- Is "approved" a fact about the article, or about one revision?
- What stops two page loads from both performing the same release?

## Extra challenge

Let the publisher schedule an issue: several approved articles that release together.
