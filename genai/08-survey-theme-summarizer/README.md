# 08. Survey Theme Summarizer

Build a tool that groups similar survey comments into themes. It helps a student council see common problems, with real examples and correct counts.

**Time:** about 6–10 hours

Before you start, you should know how to send a list of records to a language model, ask for structured output (named fields, such as JSON), and group records by ID. You also need a simple way for a person to change a record. Any local or hosted model is fine.

## What to build

- Accept a survey question and comments with unique IDs. Skip blank comments and report how many were skipped.
- Ask the model for a list of themes (ID and name of at most four words). For each comment, ask for its ID, one theme ID or `unclear`, a supporting quote, and the bus `route` it names, or null.
- Check that every comment ID appears exactly once, with no unknown IDs. Theme IDs must exist, quotes must appear in that comment, and a route must be stated there.
- Count comments in code. Show each theme's count and up to two example comments.
- Let a reviewer move a comment or mark it unclear, then update counts. If a model reply fails a check, retry once, then show the comments ungrouped with an error.

## Sample survey

Question: "What should we improve about the campus bus?"

| ID | Comment |
| :--- | :--- |
| C1 | Route 5 was 20 minutes late again this morning. |
| C2 | The evening bus never arrives on time. |
| C3 | I missed class because my bus came 15 minutes late. |
| C4 | The 8 a.m. bus is so full that I have to stand by the door. |
| C5 | Route 12 is packed after lectures. There is nowhere to sit or stand. |
| C6 | The sign at the library stop is broken, so I cannot read the times. |

Add this later: **C7:** It could be better.

## Build and check

1. Group C1–C6. Check that C1, C2, and C3 share a lateness theme, C4 and C5 share a crowding theme, and C6 has a sign theme. The counts are 3, 2, and 1.
2. Check the routes: C1 names Route 5 and C5 names Route 12. The other four must be null. "8 a.m." is a time, not a route.
3. Add C7 and run again. It should be `unclear`. The counts are 3, 2, 1, and 1 unclear, for 7 comments. As the reviewer, move C2 to `unclear`. Check for 2, 2, 1, and 2.
4. Feed your validator a made-up reply that lists C1 twice, leaves out C6, and adds C9. Check that it is rejected with a clear message.

## Hints

- Never ask the model for totals. IDs let your code count.
- Decide what happens to reviewer changes if the grouping runs again.

## Extra challenge

Let reviewers merge and rename themes. Check that no comment is lost and the total stays the same.
