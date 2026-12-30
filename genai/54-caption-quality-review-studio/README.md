# 54. Caption Quality Review Studio

Build a studio where a person corrects machine-made captions and sees where mistakes cluster. It helps video volunteers decide what to check first.

**Time:** about 10–14 hours

Before you start, you should know how to run a speech-to-text model (it turns audio into words), handle timestamps, and compare two word lists using edit distance (the fewest word changes). Any local or hosted model is fine.

## What to build

- Load timed captions from a model or a file. Let a person edit the text and times while keeping the original draft.
- Mark a caption `needs_review` if its end is not after its start, or it lies wholly inside a marked silence. Keep other captions usable, and leave marked ones out of the export.
- Before comparing, ignore case and punctuation, and treat number words from one to twenty as digits.
- Label each error. An inserted word is `extra`. A deleted word is `missing`. A changed word is `number` if the reviewed word is a number, `name` if it is in your name list, and otherwise `other`.
- Report error counts by type and by 10-second window, using caption start times. List all windows tied for most errors.
- Word error rate is total errors divided by reviewed words. With no reviewed words, show "not available".

## Sample captions

Name list: Maple, Priya, Nandan. Silence: 14.0 to 20.0 seconds.

| ID | Start–end (s) | Model draft | Reviewed |
| :--- | ---: | :--- | :--- |
| C1 | 0.0–4.0 | Welcome to the Maple Street workshop. | Welcome to the Maple Street workshop. |
| C2 | 4.0–9.0 | Your host today is Priya Nathan. | Your host today is Priya Nandan. |
| C3 | 9.0–14.0 | We have 50 seats and 4 tables. | We have 15 seats and 4 tables. |
| C4 | 20.0–25.0 | Please sign in by half past. | Please sign in by half past ten. |
| C5 | 25.0–30.0 | Tea is served in the room B. | Tea is served in room B. |

Also record a 30-second clip reading the reviewed lines at these start times, with silence from 14 to 20 seconds.

## Build and check

1. Load the table and compare. Expect one each of `name`, `number`, `missing`, and `extra`. That is 4 errors in 32 reviewed words, or 12.5%.
2. Group by time. Windows 0–10 and 20–30 have two errors each. Window 10–20 has none.
3. Change C5's end to 24.0. It becomes `needs_review`, and the export holds C1 to C4. Then add a made-up caption "Thanks for watching" from 15.0 to 18.0. It must also be marked.
4. Run your model on the clip. Correct its captions and report its scores. They may differ from the sample. Check that the original draft is unchanged.

## Hints

- Store draft text, reviewed text, and times separately.
- Test the comparison on two tiny sentences before using whole captions.

## Extra challenge

Compare two speech models on the same clip and reviewed text.
