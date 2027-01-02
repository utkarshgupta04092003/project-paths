# 06. Clinic Waiting Queue

Build a queue for a made-up clinic that always calls the most urgent patient. It helps the front desk when urgency changes or someone goes home.

**Time:** about 8–12 hours

Before you start, you should know functions, lists, maps and how a binary tree has parents and children.

## What to build

- Write your own heap: a tree stored in a list, where each parent comes before its children in calling order. Do not use a library heap or sort.
- Urgency is 1 (most urgent) to 5. Lower urgency numbers go first. Ties go to the earlier arrival. Each successful arrival gets the next arrival number, starting at 1.
- `arrive NAME U`, `change NAME U` and `leave NAME` add, reorder and remove patients. A change keeps the arrival number.
- `next` calls and removes the first patient. `peek` only shows them. On an empty queue, both print `empty`.
- `position NAME` gives the place in calling order, starting at 1. It may look at every patient. `list` shows all in calling order without changing the queue.
- Errors change nothing: `already waiting`, `not waiting` and `bad urgency`. A patient who left or was called may arrive again with a new number.

## Sample commands

```text
arrive Ana 3
arrive Bo 3
arrive Cy 2
arrive Dev 4
arrive Eve 5
arrive Fay 3
arrive Gil 1
arrive Hal 4
next
next
change Eve 3
change Ana 4
position Ana
leave Fay
arrive Fay 3
arrive Bo 1
change Zed 2
change Bo 6
next
arrive Ivy 1
arrive Jo 5
next
list
```

## Build and check

1. First write a slow version with an unordered list, scanning for the best patient. The two `next` commands after Hal call Gil, then Cy.
2. Write the heap and compare it with the slow version after every command. `position Ana` is 4.
3. Run the rest. The three commands after Fay returns fail with `already waiting`, `not waiting` and `bad urgency`. The last two `next` commands call Bo, then Ivy. `list` is Eve, Fay, Ana, Dev, Hal, Jo. Save after each command. After a restart the list is the same and the next arrival gets number 12.
4. Clear the queue. Add P1 to P100000 in order, patient Pi having urgency `1 + (i mod 5)`. Then `change P4 1`. The next three calls are P4, P5, P10. Count comparisons between two patients: each `next`, `change` or `leave` may use at most 32. The slow version needs 99999 to find the first patient.

## Hints

- Keep a map from each name to its place in the heap. Every swap must update it.
- A changed or replaced entry may need to move up or down.

## Extra challenge

Every 30 minutes on a test clock, make each waiting patient one level more urgent, down to 1.
