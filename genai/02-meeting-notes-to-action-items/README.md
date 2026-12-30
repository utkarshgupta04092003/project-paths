# 02. Meeting Notes to Action Items

Build a tool that turns messy meeting notes into a short list of tasks people agreed to do.

**Time:** about 4–6 hours

Before you start, you should know how to send text to a language model and read its response. Choose a local or hosted model.

## What to build

- Accept meeting notes and return a JSON list. Each item has a task, owner, due date, and a short quote from the notes that supports the task.
- Include clear commitments. Leave out ideas that people only discussed and work they already finished.
- Use null for a missing owner or due date. Write a date as year-month-day when the notes give a full date.
- Check that the response has the expected fields and that each supporting quote appears in the input. If the response cannot be used, show an error instead of displaying it as a finished list.
- Use made-up meeting notes for your examples.

## Sample notes

> Riya will send the club budget by June 12, 2026. We might order new signs. Leo finished the poster yesterday. Someone needs to book the hall. No date or owner was set for that task.

The result should contain two tasks. Riya owns the budget task and its date is 2026-06-12. The hall task has a missing owner and date. Both entries point to text from the notes.

## Build and check

1. Run the sample. Check for exactly two tasks and no entries for signs or the finished poster.
2. Try “Nina agreed to share the agenda. No deadline was set.” Check for Nina as owner and a missing date.
3. Try “We talked about next year's theme and ended the meeting.” Check for an empty list.
4. Feed your response checker an item with a made-up quote or a missing field. Check that it rejects the item or the full response with a clear message.

## Hints

- Give the model a short description of what each field means.
- Check the shape of the result and the evidence separately. A valid field can still contain a wrong answer.

## Extra challenge

Ask a second person to write five sample notes. Check the results before changing your instructions and record the kinds of errors you find.
