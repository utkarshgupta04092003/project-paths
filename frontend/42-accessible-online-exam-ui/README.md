# 42. Accessible Online Exam UI

Build a practice exam page that helps a learner watch the time, mark doubtful questions, and keep answers safe through a reload.

**Time:** about 14–18 hours

Before you start, you should know how to build forms with radio buttons, save data in the browser, work with timestamps, and move focus (where key presses go) in code.

## What to build

- Show a Start button. The five-minute clock begins only when it is pressed. Show time left as minutes and seconds, rounding part seconds up. Reloading or closing the page must not pause or restart it.
- Show one question at a time, with a question list marking each as Answered or Not answered, and Flagged if marked for review. Save every answer and flag at once.
- Submit opens a confirmation giving the unanswered and flagged counts. Escape or Cancel closes it and returns focus to Submit.
- After submission, or when time reaches 0:00, show “Submitted” or “Time is up”. Keep answers visible but locked. An open confirmation closes when time ends.
- A second tab shares the clock. Trying to change a finished attempt there only shows that it ended. “Start over” appears only after the end.
- Make everything work by keyboard. Announce one minute left and the end to screen readers (software that reads the page aloud), not every second. Fit 360 pixels wide without sideways scrolling.

## Sample exam

| Question | Choice 1 | Choice 2 | Choice 3 |
| :--- | ---: | ---: | ---: |
| 1. What is 7 × 8? | 54 | 56 | 64 |
| 2. Which number is prime? | 21 | 29 | 33 |
| 3. How many minutes are in 2.5 hours? | 120 | 150 | 180 |

## Build and check

1. Open the page, wait, and reload. It should still show Start. Press Start and check for 5:00. Using only the keyboard, choose 56, flag question 2 without answering it, and choose 150 for question 3. The list should show questions 1 and 3 answered, and question 2 not answered and flagged.
2. Note the time, close the tab, wait 30 seconds, and reopen. Answers and the flag should return, with at least 30 seconds less. Press Submit. Expect 1 unanswered and 1 flagged. Press Escape and check focus. Change question 1 to 64.
3. Close the tab until the five minutes have passed. Reopen it. Expect “Time is up”, 0:00, answers 64 and 150, no answer for question 2, and locked controls. Reload and check again.
4. Press Start over, then Start. Open a second tab. In the first, choose 29, submit, and confirm. In the second, try choosing 21. It should show “Submitted”, and reloading either tab should show 29. Check the layout at 360 pixels wide.

## Hints

- Save the moment the exam ends, not the number of seconds left.
- Before saving a change, check the saved attempt, not only what this tab remembers.
- Timers can run late in background tabs. Work out time left from the current clock.

## Extra challenge

Add a setup choice for 25% or 50% extra time, fixed once the exam starts.
