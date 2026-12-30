# 03. Practice Quiz Generator

Build a tool that turns a short reading passage into a multiple-choice quiz. Students should see why an answer is correct after they respond.

**Time:** about 5–8 hours

Before you start, you should know how to ask a language model for a response with named fields and check that response.

## What to build

- Take a passage and ask the model to make three questions. Each question has four different options and exactly one right answer.
- Include the right option, a short explanation, and a quote from the passage that supports the answer.
- Show the questions with their options first. After a student submits, show the score, the right answers, and explanations.
- Check that the options are different, the right answer matches one option, and the quote exists in the passage. Show a clear message if there is too little material or if the model returns a quiz that fails your checks.

## Sample passage

> At Maple Garden, volunteers water seedlings on Mondays and Thursdays. The compost bin is beside the north gate. Visitors collect hand tools from the blue shed. The garden closes at 6 p.m.

A question could ask where visitors collect tools. The correct option is the blue shed. The sentence about hand tools supports that answer.

## Build and check

1. Generate a quiz from the sample passage. Check all three questions by hand. Each should ask about a different fact and have exactly one answer supported by the passage.
2. Answer two questions correctly and one incorrectly. Check that the app shows 2 out of 3 and explains the missed answer.
3. Try a one-word passage. Check that the tool asks for more material instead of showing a quiz.
4. Give your response checker a question with two identical options or a quote that does not appear in the passage. It should reject the quiz.

## Hints

- Keep the quiz data and the student's answers separate.
- A quote check confirms the words came from the source. Read the quote to check that it actually supports the answer.

## Extra challenge

Add a short-answer mode. Show a suggested answer and supporting quote so students can judge their own response.
