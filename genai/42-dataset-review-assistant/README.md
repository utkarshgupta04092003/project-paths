# 42. Dataset Review Assistant

Build a tool that suggests labels for feedback comments and sends the unclear ones to a person. It helps a school office sort feedback without hiding doubtful cases.

**Time:** about 8–11 hours

Before you start, you should know how to get named fields from a language model and save a person's changes. Any local or hosted model is fine.

## What to build

- Load comments with unique IDs. The labels are `facilities` (rooms and equipment), `scheduling` (times and dates) and `unclear`.
- Ask for each comment's `id`, `label`, `second_label` (`facilities`, `scheduling` or null) and a `quote`.
- Require every ID exactly once, allowed labels, a second label that differs from the first, and a quote copied from that comment. Retry once, then send all comments to review with no suggestion.
- Queue a comment for review if its label is `unclear` or it has a second label. Accept the others, but let the reviewer change them.
- Apply this rule to two-label comments: use the label for what the writer asks to change. If no change is asked for, use `unclear` and mark it `ambiguous`.
- Store `suggested` and `final` labels separately. Running the model again must never overwrite a reviewer's final label. Keep everything after a restart.

## Sample data

Never send the trusted label to the model.

| ID | Comment | Trusted label |
| :--- | :--- | ---: |
| C1 | The projector in Room 2 is broken. | facilities |
| C2 | Two of my lab sessions are at the same time. | scheduling |
| C3 | The library chairs wobble. | facilities |
| C4 | The exam timetable came out only two days early. | scheduling |
| C5 | Please keep the study hall open later than 6 p.m. | scheduling |
| C6 | The heating in the gym does not work. | facilities |
| C7 | Things could be nicer. | unclear |
| C8 | The only lab with working computers is booked during our class. | unclear |
| C9 | Move our Friday class so it ends before the last bus. | scheduling |
| C10 | The water tap near the field leaks. | facilities |

Recorded suggestions for testing without a model:

| IDs | `label` | `second_label` |
| :--- | ---: | ---: |
| C1, C3, C5, C6, C10 | facilities | null |
| C2, C4, C9 | scheduling | null |
| C7 | unclear | null |
| C8 | facilities | scheduling |

## Build and check

1. Write the validator. Feed it a made-up reply that lists C1 twice, leaves out C10 and labels C2 `parking`. Check that it is rejected with a reason.
2. Load the recorded suggestions. The queue holds only C7 and C8. Eight comments are accepted, and 7 of those 8 match the trusted label. C5 is the miss.
3. As reviewer, set C7 to `unclear`, set C8 to `unclear` and `ambiguous`, and change C5 to `scheduling`. Final counts are 4 facilities, 4 scheduling and 2 unclear. The suggested labels for C5 and C8 still say `facilities`.
4. Run a real model and show where it differs from the trusted labels. C5, C7 and C8 keep your final labels, also after a restart.

## Hints

- Route on fields your code can test, not on how sure the model sounds.
- Record who set each final label.

## Extra challenge

For each suggested label, show how often the reviewer agreed.
