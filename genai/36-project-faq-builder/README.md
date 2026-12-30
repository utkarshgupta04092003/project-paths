# 36. Project FAQ Builder

Build a tool that groups repeated questions from a project chat and drafts sourced FAQ answers (a list of common questions). It saves team members from answering the same thing many times.

**Time:** about 8–11 hours

Before you start, you should know how to store records with IDs and statuses, check that a quote appears in a text, and ask a language model for named fields. Any local or hosted model is fine.

## What to build

- Skip and count blank messages. A message matching an earlier one, ignoring letter case and outer spaces, joins its group without a model call.
- Ask the model to put the other messages into `groups`, each with `question` and `message_ids`. Messages share a group only if one answer fully answers both. Every ID appears exactly once.
- For each group, ask for `status` (`answered` or `needs_writer`), `answer` (at most 40 words or null), and `sources`, each with a note ID and an exact `quote`.
- An answered entry needs a source. Numbers written with digits in its answer must appear in its quotes. A `needs_writer` entry has no answer or sources.
- Entries start as `draft`. A person can publish only an answered entry. Editing a published entry returns it to draft.
- If a reply fails a check, retry once, then show the questions unprocessed with an error.

## Sample notes

| ID | Note |
| :--- | :--- |
| S1 | The team meets every Tuesday at 16:00 in Room 4. |
| S2 | Borrow sensors from the equipment desk. Return them within 7 days. |
| S3 | Upload progress photos to the shared folder by Friday. |

Add this later: **S4:** There is no budget for new motors this term.

## Sample messages

| ID | Message |
| :--- | :--- |
| Q1 | When do we meet? |
| Q2 | What day and time is the team meeting? |
| Q3 | Where do I get a sensor? |
| Q4 | How long can I keep a borrowed sensor? |
| Q5 | When are progress photos due? |
| Q6 | Is there a budget for new motors? |

## Build and check

1. Group Q1–Q6. Expect five groups: Q1 and Q2 together, the others alone.
2. Draft answers. Four are `answered`, citing S1, S2, S2, and S3. Q6 is `needs_writer` and cannot be published.
3. Publish the meeting entry. Add Q7, "when do we meet?", and a blank message. Q7 joins Q1 without a model call, there are still five groups, and one message is skipped.
4. Feed your validator a made-up meeting answer saying 17:00 and quoting S1: reject it. Then add S4 and redraft only Q6's group. It should be `answered`, citing S4, while the meeting entry stays published.

## Hints

- Group first, then draft. One request doing both is harder to check.
- Sending a whole short note set is fine here.

## Extra challenge

Flag a published entry as stale when a note it quotes is later edited or removed.
