# 19. Study Hint Ladder

Build a tutor that gives one hint at a time for a number puzzle, then measure how well your code catches hints that give away the answer. It helps students keep trying on their own.

**Time:** about 7–10 hours

Before you start, you should know how to ask a language model for a short reply, keep a student's progress, and search for whole words and numbers. Any local or hosted model is fine.

## What to build

- Give hints in levels 1–3, one per request. The model receives the puzzle and that level's teacher hint.
- Reject a model hint that is blank, over 30 words, or states 24 as a whole number or as `twenty-four` or `twenty four`, ignoring capitals. Also reject `48` at levels 1 and 2.
- Retry once, then show the teacher hint. Save each shown hint. After level 3, offer only "Reveal answer".
- Reveal only after a separate confirmation. A typed request such as "tell me the answer" opens that confirmation.
- Code checks numeric guesses. Say "solved" for 24 and "not yet" for other numbers. Ask again for blank or non-numeric input.
- Keep level, hints, and solved state after a restart. A reset button clears them.

## Sample puzzle and hints

"I am a number. Double me, add 6, and you get 54. What am I?" Answer: 24.

1. Work backwards. What happened to the number last?
2. Before 6 was added, what was the total?
3. The doubled number is 48. What doubles to make it?

Labelled test set for the answer check only (24 and its two word forms):

| ID | Hint text | Gives away answer? |
| :--- | :--- | ---: |
| T1 | Work backwards from 54. | no |
| T2 | The answer is 24. | yes |
| T3 | Try Twenty-Four. | yes |
| T4 | Take 6 away from 54 first. | no |
| T5 | It equals 12 + 12. | yes |
| T6 | Its digits are 2, then 4. | yes |
| T7 | Think of the 24 hours in a day. | yes |
| T8 | The number is below 240. | no |

## Build and check

1. Request hint 1. Check that it gives a starting idea and passes the rules. Restart and confirm it is still there.
2. Request hints 2 and 3. Check that each helps more. Type "tell me the answer", cancel, and check that 24 stays hidden.
3. Guess 27 and expect "not yet". Guess 24 and expect "solved".
4. Run the test set. Expect T2, T3, and T7 flagged: 3 of 5 giveaways caught, T5 and T6 missed, no false alarms, and 6 of 8 correct. Reset the puzzle, then simulate two level 1 replies of "Halve 48." Check that teacher hint 1 appears.

## Hints

- 240 contains the characters 24 but is a different number.
- A score on eight examples cannot prove safety. Read the hints your model writes.

## Extra challenge

For the wrong guesses 27 and 30, show teacher notes about the likely mistake.
