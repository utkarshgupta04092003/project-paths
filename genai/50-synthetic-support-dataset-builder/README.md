# 50. Synthetic Support Dataset Builder

Build a tool that drafts made-up support questions, removes repeats and shows which topics still need examples. It helps a team prepare test data without using real customer messages.

**Time:** about 10–14 hours

Before you start, you should know how to ask a language model for named fields, compare sets of words and save review decisions. Any local or hosted model is fine.

## What to build

- For each topic, send its seed (example question) and ask for `topic_id` and five `questions`. Require the requested topic and exactly five strings, each at most 20 words and ending in `?`. Retry once, then report the topic as failed.
- Remove exact repeats: lowercase, delete punctuation and collapse spaces, then keep the first copy.
- Next, compare every remaining pair. Score = shared different words ÷ all different words in both. At 0.6 or more, a person keeps both or removes one.
- For each remaining question, ask a model for `scope`: a topic ID or `out_of_scope`. Retry once on any other value, then send it to the person. The person can override.
- Count accepted questions per topic in `scope`. Undecided and out-of-scope ones do not count. Show how many each topic lacks to reach five.
- Keep each question's source seed, status and decisions after a restart.

## Sample topics

| ID | Topic | Seed |
| :--- | ---: | ---: |
| T1 | Password | How do I reset my password? |
| T2 | Library loans | How long can I keep a library book? |
| T3 | Printing | How do I add print credit? |
| T4 | Campus Wi-Fi | How do I join the campus Wi-Fi? |

## Sample recorded candidates

Load these to test without generating. Scope is the recorded model reply.

| ID | Question | Made for | Scope |
| :--- | :--- | ---: | ---: |
| S1 | How do I reset my password? | T1 | T1 |
| S2 | how do i reset my password | T1 | T1 |
| S3 | How can I reset my password? | T1 | T1 |
| S4 | Where is the password reset link? | T1 | T1 |
| S5 | How long can I keep a library book? | T2 | T2 |
| S6 | Can I renew a library book? | T2 | T2 |
| S7 | How do I add print credit? | T3 | T3 |
| S8 | Is there a swimming pool pass? | T4 | out_of_scope |

## Build and check

1. Run the repeat checks. S2 is removed as a copy of S1. Only S1 and S3 are flagged: 5 shared words of 7, about 0.71. S5 and S6 score 5 of 9, so they are not flagged.
2. Apply scope and remove S3 as the reviewer. Five questions count: T1 has 2, T2 has 2, T3 has 1, T4 has 0. They lack 3, 3, 4 and 5. S8 shows `out_of_scope`.
3. Feed the validator a made-up generation reply with four questions for T1, and a scope reply of `T9`. Both are rejected.
4. Generate five new questions for each topic with a real model and run the same checks. Restart and check that S3 stays removed and no question is added twice.

## Hints

- Word overlap finds similar wording, not equal meaning. Let the person decide.
- Run the free checks before spending model calls.

## Extra challenge

Keep a separate set of human-written examples and flag generated questions that nearly copy them.
