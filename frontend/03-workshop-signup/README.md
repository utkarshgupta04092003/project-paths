# 03. Workshop Signup

Build a three-step signup form for a school workshop. Use sample names and email addresses. The final step shows a confirmation on the page.

**Time:** about 5–8 hours

Before you start, you should know how to read values from a form and show a message when a value is wrong.

## What to build

- Step 1 collects a name and email address. Both are required.
- Step 2 asks the student to choose a workshop and whether they will attend in person or online. Both choices are required.
- Step 3 shows the details for review. Let the student go back to edit an answer before confirming.
- Show the current step. Keep answers when the student goes backward or forward.
- Show errors next to the affected fields. Move keyboard focus to the first field with an error, or to the new step's heading after a successful move.

## Sample workshops

| Workshop | Time |
| --- | --- |
| Poster Design | Saturday, 10 a.m. |
| Public Speaking | Saturday, 2 p.m. |

## Build and check

1. Try to continue with a blank name or an email like “alex”. Check that the form stays on step 1 and explains what to fix.
2. Enter “Alex Rao” and “alex@example.com”. Choose Poster Design and Online. Check that all four answers appear on the review screen.
3. Go back, choose In person, and continue. Check that the name and email stayed the same and the review shows the new choice. Confirm once and check for a confirmation.
4. Repeat the flow using only the keyboard. Check that you can tell which field or step you are on.

## Hints

- Keep the answers together so every step can read and update them.
- Read [W3C's guide to multi-page forms](https://www.w3.org/WAI/tutorials/forms/multi-page/) for examples of how to show progress.

## Extra challenge

Save a draft on the same browser so the student can continue after closing the page. Clear the draft after confirmation.
