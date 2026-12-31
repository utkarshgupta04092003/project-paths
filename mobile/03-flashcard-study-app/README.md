# 03. Flashcard Study App

Build a phone app that shows question cards and brings back the harder ones sooner. It helps a learner spend time on what they have not yet remembered.

**Time:** about 8–12 hours

Before you start, you should know how to move between screens, save linked records such as decks and their cards, split text into lines, and add days to a date.

## What to build

- Create decks. Add cards by pasting one `front|back` line each. A line needs exactly one `|` and text on both sides after trimming. Report bad lines by number. Skip a front already in the deck, ignoring case, and report it as a duplicate.
- Cards sit in box 1, 2 or 3. New cards are in box 1 and due today.
- A study session holds the cards due today or earlier: lowest box first, then oldest due date, then the order added. Show the front, then the back on request, then **Right** and **Wrong**.
- Right moves a card up one box, to at most 3. It is next due in 3 days for box 2, or 7 days for box 3. Wrong moves it to box 1, due tomorrow.
- Save each answer at once. When no card is due, show the next due date. A deck view shows each card's box and due date, and a count for each box.
- Rotation keeps the current card and whether its back is showing. A screen reader must not read the back before it is shown.
- Add a test setting that fixes today's date until you turn it off.

## Sample cards

Set the date to 1 April 2027, create the deck `Spanish basics`, and paste:

```text
hola|hello
gato|cat
perro|dog
casa|house
agua|water
pan|bread
Hola|hi
libro|
sol|sun|star
```

## Build and check

1. Import the text. Six cards are added, line 7 is a duplicate, and lines 8 and 9 are bad. Paste it again. Nothing is added, lines 1–7 are duplicates, and lines 8 and 9 are bad.
2. Study. Answer hola Right, gato Wrong and perro Right. Force-close and reopen. casa, agua and pan remain, in that order. Answer Right, Right, Wrong. No card is due, and the next date is 2 April.
3. Set 2 April. Only gato and pan are due. Answer both Right. Set 3 April: nothing is due. Set 4 April: hola, perro, casa and agua are due. Answer perro Wrong and the other three Right.
4. Set 5 April. The order is perro, gato, pan. Show perro's back and rotate. It stays open. Answer all three Right. Box 2 holds only perro, due 8 April. Box 3 holds five cards: hola, casa and agua are due 11 April, and gato and pan are due 12 April. Show these counts and dates in a deck view.

## Hints

- A card needs only its text, box, due date and order number.
- You can work out the remaining session from the due dates.
## Extra challenge

Let the learner type the answer and compare it, while still allowing them to mark a near miss as Right.
