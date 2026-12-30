# 24. Conversation Summary Memory

Build a study chat that remembers a few facts about a student instead of the whole conversation. Students can see, correct, and remove what it remembers.

**Time:** about 7–10 hours

Before you start, you should know how to ask a language model for named fields, update records by ID, and save them across restarts. Any local or hosted model is fine.

## What to build

- Keep at most one fact per key: `nickname`, `study_time` (`morning`, `afternoon`, or `evening`), `subject`, and `explanation_style`. A value has at most five words.
- Send the model only the saved facts and the latest message, never the chat history.
- Ask for `changes` (each `set` or `forget`, with a key, a quote, and a value for `set`), `answer` (at most 40 words), `known` (false only when asked for something not saved), and `used_fact_ids`.
- Check that keys are allowed, quotes appear in the latest message, and each set value appears in its quote, ignoring case. Used IDs must exist after the changes. When `known` is false, the list is empty.
- Your app gives each new fact an ID. Replacing a value keeps the ID. Setting the same value again adds nothing.
- Show the facts with buttons to edit and delete them. If a reply fails a check, retry once, then show an error and change nothing. Ignore blank messages.

## Sample chat

1. `Hi, call me Pim. I like to study in the morning.`
2. `I am revising fractions.`
3. `Actually, I study in the evening now.`
4. `When should I plan my next session?`
5. `Forget when I like to study.`

## Build and check

1. Send messages 1 and 2. Check for three facts: Pim, morning, and fractions. Send message 2 again and check that there are still three.
2. Send message 3. The `study_time` fact keeps its ID and now says `evening`. Send message 4. The answer points to the evening and lists that fact's ID.
3. Send message 5, then start a fresh chat and ask `When do I like to study?` Expect `known` false and no time of day. Edit `subject` by hand to `decimals`, then ask `What am I revising?` The answer says decimals.
4. Restart the app. Only the nickname and subject facts remain. Feed your validator a made-up reply that sets `study_time` to `night`, quoting "I study at night", for message 4. Then feed it one that uses fact ID `F99`, which you never issued. Check that both are rejected.

## Hints

- Inspect what you really send to the model. A deleted fact must not hide in an old message or summary.
- Apply all changes together, after every check passes.

## Extra challenge

Keep a history of memory edits showing the old value, new value, time, and whether the chat or a button made it. Deleting a fact should also erase its old values.
