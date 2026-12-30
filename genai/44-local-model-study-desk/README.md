# 44. Local Model Study Desk

Build a desk that runs a model on your own device and compares answer quality and speed under two settings. It helps a student choose a setup that suits their computer.

**Time:** about 8–12 hours

Before you start, you should know how to run a local model (one on your device), call it from code and time the call. A small model is fine.

## What to build

- Ask each question with the passage under two settings, such as two model sizes or output limits.
- Ask for `answer`: the value or `unknown`. It is valid if it has one to five words. Do not retry.
- It is correct if it matches an accepted answer after lowercasing, trimming and removing a final full stop.
- Failed calls and invalid replies count as wrong. Count failed calls and leave them out of timing.
- Show the score and the median time: the middle sorted time, or the average of the two middle ones.
- If passage plus question exceeds 150 words, show a message and do not call the model.
- Save each answer and time with device, model version and settings.

## Sample passage

> The Tilby Science Club meets on Thursdays in Room 14. It has 23 members. The leader is Ms. Arden. Meetings start at 4 p.m. and last 90 minutes. The yearly fee is 6 tokens. The club built a weather station in March. Its mascot is an owl. Members wear green badges.

## Sample questions and recorded results

A and B are made-up results. Times are in milliseconds.

| Question | Accepted | A answer | A ms | B answer | B ms |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Q1. Which day does the club meet? | thursday, thursdays | Thursday | 400 | Thursdays | 900 |
| Q2. What is the room number? | 14 | 14 | 500 | 14 | 1000 |
| Q3. How many members are there? | 23 | 32 | 450 | 23 | 950 |
| Q4. What is the leader's surname? | arden | Arden | 600 | Arden. | 1100 |
| Q5. At what hour (p.m.) do meetings start? | 4 | 4 | 550 | 4 | 1050 |
| Q6. How many minutes do they last? | 90 | 90 | 500 | 90 | 1000 |
| Q7. How many tokens is the fee? | 6 | 6 | 480 | 6 | 980 |
| Q8. What is the mascot? | owl | owl | 520 | Owl | 1020 |
| Q9. What colour are the badges? | green | green | 470 | green | 970 |
| Q10. In which year was the club founded? | unknown | 1990 | 2000 | 2001 | 1500 |

## Build and check

1. Score the recorded results. A gets 8 of 10 with a median of 500 ms. B gets 9 of 10 with a median of 1000 ms.
2. Feed the validator an empty `answer` and a twelve-word sentence. Both are invalid. Paste the passage four times with Q1 and check for the limit message and no model call.
3. Run all ten questions under both of your settings. Check every score by hand once. Q10 is correct only if the answer is `unknown`.
4. Repeat your slowest question five times and show median, fastest and slowest. Restart and check that results remain.

## Hints

- The first call may include loading the model, so warm up first.

## Extra challenge

Add a third setting and chart correct answers against median time.
