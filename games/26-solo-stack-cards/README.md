# 26. Solo Stack Cards

Build a one-player card puzzle with your own small deck of lantern cards. It suits someone who wants a few quiet minutes of planning.

**Time:** about 10–15 hours

Before you start, you should know lists used as stacks (the last card added is taken first) and how to handle dragging or two clicks.

## What to build

- The deck has red and blue cards numbered 1–6. There are three columns, a stock (face-down draw pile), a waste (drawn cards) and one home pile per colour.
- A home pile takes its colour in order from 1 to 6. Only the top waste card or the last card of a column can go home. Cards never leave home.
- A card may go on a column's last card if it is exactly 1 lower and the other colour. An empty column takes only a 6.
- You may move a face-up card together with all cards after it, using the same rules for the first card.
- When a move uncovers a face-down card, it turns up.
- Draw moves one stock card to the waste. With an empty stock, Draw instead turns the waste back into the stock, in the same draw order. This is allowed once.
- Score 10 for each card sent home and 5 for each card turned up. Turning the waste costs 10, but the score never goes below 0.
- All 12 cards home wins. Illegal actions change nothing. Restart repeats the deal. Normal play shuffles; test mode loads a deal.

## Sample deal

Cards are listed from first to last. Brackets mean face down.

```text
Column 1: (R3) B5
Column 2: (B1) R4
Column 3: (B2) R1
Stock, drawn in this order: B6 R2 B3 R5 R6 B4
```

## Build and check

1. Try moving R1 onto B5: rejected. Send R1 home, move R4 onto B5, then send B1 and B2 home. The score is 40 and columns 2 and 3 are empty.
2. Draw B6 and put it in column 2. Try moving B5 and R4 onto it: rejected, same colour. Draw R2 and B3 and send both home. Draw R5 and put it on B6. The score is 60.
3. Draw R6 into column 3. Move B5 and R4 onto it; R3 turns up. Send R3, R4 and R5 home. Draw B4 and send it, then B5, B6 and R6. You win with 135.
4. Restart and only draw. After six draws, the seventh turns the waste back, with score 0. The eighth shows B6 again. After six draws in this second round, the next Draw is rejected.

## Hints

- Write one function that answers "May this card go here?" and use it for every move.
- Check the whole move before removing any card.

## Extra challenge

Add Undo that restores cards, face-up state, score and the turned-waste flag together.
