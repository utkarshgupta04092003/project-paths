# 09. Course Order Planner

Build a planner that puts courses in an order that respects prerequisites (courses needed first). It helps a student see how many terms a goal will take.

**Time:** about 8–12 hours

Before you start, you should know functions, lists, maps, and graphs (items joined by arrows).

## What to build

- Read lines `CODE: prerequisite, prerequisite`. Repeated prerequisites count once. Reject a repeated course line or an unknown prerequisite, naming it.
- `order` prints a valid order (a topological sort). Among courses ready to take, choose the alphabetically smallest code.
- `terms` groups courses into the fewest terms. A term has no size limit, and a prerequisite must be in an earlier term.
- `goal CODE` plans only what that course still needs. `passed CODE` marks a course done. A passed course counts as met, and its own prerequisites are not needed because of it.
- A cycle is a loop of courses that need each other. `order` and `terms` then list the plannable courses, one exact cycle, and the courses blocked but outside it. Write the cycle in "take before" direction, starting at its smallest code. If there are several, any one will do.

## Sample catalogue

```text
AL1: DS1, MA2, DS1
AR1:
DB1: PR2
DS1: PR2, MA1
MA1:
MA2: MA1
ML1: AL1, ST1
NW1: OS1, PH1
OS1: DS1
PH1: MA1
PR1:
PR2: PR1
ST1: MA2
WEB1: PR1, DB1
```

## Build and check

1. Load and order. The result is AR1, MA1, MA2, PH1, PR1, PR2, DB1, DS1, AL1, OS1, NW1, ST1, ML1, WEB1.
2. `terms` needs 5: (AR1, MA1, PR1), (MA2, PH1, PR2), (DB1, DS1, ST1), (AL1, OS1, WEB1), (ML1, NW1). `goal ML1` covers 8 courses in 5 terms. After `passed MA1`, `PR1`, `PR2`, it takes 3: (DS1, MA2), (AL1, ST1), (ML1).
3. In a fresh run, `passed OS1`. `goal NW1` is (MA1), (PH1), (NW1).
4. In a fresh run, change `PR1:` to `PR1: OS1`. The plannable courses are AR1, MA1, MA2, PH1, ST1. The cycle is DS1 → OS1 → PR1 → PR2 → DS1. Blocked: AL1, DB1, ML1, NW1, WEB1. `goal ST1` still works. Then generate 100000 courses in a chain, each needing the one before. It needs 100000 terms. Count each prerequisite pair when ordering processes it: at most 99999, without crashing.

## Hints

- Count how many unmet prerequisites each course has, and update only the courses that follow the one just taken.
- Courses left over are not all in a cycle. Walk backwards through unmet prerequisites until one repeats.

## Extra challenge

For each course, show the longest chain of courses that leads to it.
