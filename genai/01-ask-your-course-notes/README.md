# 01. Ask Your Course Notes

Build a tool that answers a student's questions using their course notes. Show which notes support the answer so the student can check it.

**Time:** about 3–5 hours

Before you start, you should know basic programming and have access to a language model. You can use a model on your computer or one you access online.

## What to build

- Take a question and answer it using the notes below.
- Give the note ID for each fact in the answer. For example, use N3 when you give the room for office hours.
- Use more than one note when the answer needs facts from several notes.
- Say when the notes do not answer a question. If they answer only part of it, give that part and say what is missing.
- If the question is blank, ask the student to enter one.

## Sample notes

| ID | Note |
| --- | --- |
| N1 | Lab reports are due by 5 p.m. on the Friday after each lab. Submit them through the course portal. |
| N2 | Students can submit a lab report up to 48 hours late and lose 10 percentage points. After 48 hours, the report gets no credit. |
| N3 | Office hours are on Wednesdays from 2 to 3 p.m. in Room 204. |

## Build and check

1. Ask “Where are office hours?” The answer should say Room 204 and point to N3.
2. Ask “When is my report due, and what happens if I submit it one day late?” The answer should say Friday at 5 p.m. and explain the 10-point penalty. Check that it points to N1 and N2.
3. Ask “What textbook should I buy?” The answer should say the notes do not name a textbook. Then ask “Where are office hours, and can I attend online?” Check that it gives the room from N3 and says the notes do not mention online attendance.
4. Ask “What’s the latest I can turn in a report and still receive credit?” Check for Sunday at 5 p.m. and references to N1 and N2.
5. Submit a blank question. Check that the tool asks you to type one.

The model may use different words each time. Check that the facts are correct and that the notes it points to support them.

## Hints

- Start by giving the model all three notes along with the question. Keep the note IDs next to their text.
- Tell the model what to say when it cannot find an answer in the notes.
- Open each note the answer points to and check that it contains the information used.

## Extra challenge

Add more notes. Give the model only the notes that seem useful for each question. Try the same questions again and check whether the answers are still correct.
