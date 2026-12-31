# 04. Reproduce That Bug Report

Turn vague complaints about a tool library into repeatable tests. This helps volunteers fix real faults and explain correct behaviour.

**Time:** about 9–12 hours

Before you start, you should know how to keep records in lists, write automated tests and reset data between tests.

## What to build

- The lending code below, with `reset()` and `setDay(n)` for tests.
- A card for each complaint: shortest calls from a reset, expected result, actual result, matching rule and verdict (bug or works as designed).
- Rules: a member may hold two loans, never two of one tool. A tool needs a free copy. A member owing more than 500 cannot borrow. A loan is due 7 days later.
- A loan may be renewed once, up to and including its due day. Renewal adds 7 days to the old due day.
- A late return costs 100 per day, at most 1000 per loan. `pay` accepts 1 up to the amount owed.
- `overdueList` shows loans past due, ordered by due day, then member, then tool (A to Z).
- A rejected call changes nothing.

## Sample code

`error` ends the call there; changes already made stay. `available(t)` returns `stock[t]`. Members are Asha, Ben and Chen.

```text
stock = {DRILL:2, SAW:1, LADDER:1}
loans = empty list of (member, tool, due, renewed)
owed = {Asha:0, Ben:0, Chen:0}
today = 0

borrow(m,t):
    if m or t is unknown: error "unknown"
    if owed[m] > 500: error "fees owed"
    if m has a loan of t: error "already borrowed"
    if stock[t] == 0: error "none left"
    stock[t] = stock[t] - 1
    if m has 2 or more loans: error "loan limit"
    add (m, t, today+7, false)
renew(m,t):
    if no loan of t by m: error "no loan"
    if loan.renewed: error "already renewed"
    if today > loan.due: error "overdue"
    loan.due = today + 7
    loan.renewed = true
giveBack(m,t):
    if no loan of t by m: error "no loan"
    if today > loan.due:
        owed[m] = owed[m] + (today - loan.due) * 100
        if owed[m] > 1000: owed[m] = 1000
    stock[t] = stock[t] + 1
    remove the loan
pay(m,amount):
    if m is unknown: error "unknown"
    if amount < 1: error "bad amount"
    owed[m] = owed[m] - amount
overdueList():
    list = loans where today > due
    return list sorted by member, then due, then tool
```

## Complaints

1. Asha: "I renewed early to be safe and lost days."
2. Ben: "I returned two very late tools. The fee looks too small."
3. A volunteer: "The ladder is on the shelf, but the app says none are left."
4. Chen: "A newer late loan appears above an older one."
5. The treasurer: "Someone owes less than zero."
6. Ben: "On day 9 I could not renew the saw I borrowed on day 0."

## Build and check

1. Type the code. On day 0 Asha borrows DRILL; on day 5 she returns it. Two drills are available and she owes 0.
2. Write the six cards. Five are bugs and one works as designed. Do not edit the code yet.
3. Shrink each sequence. Count `borrow`, `renew`, `giveBack`, `pay` and `overdueList` calls, not clock changes. Complaints 1–6 need 2, 4, 3, 3, 1 and 2 calls.
4. Turn the cards into tests and fix the five bugs. Then reset. Day 0: Asha borrows DRILL and SAW; her LADDER request is refused and one ladder remains; Ben borrows it. Day 1: Asha renews DRILL, now due day 14. Day 17: the overdue order is Asha SAW, Ben LADDER, Asha DRILL. All are returned: Asha owes 1300 and Ben 1000. Asha cannot borrow SAW, cannot pay 1400, pays 800, then borrows SAW.

## Hints

- Ask what day each action happened.
- Remove one call. Does the fault remain?

## Check your findings

| Complaint: calls | Right | Wrong |
| :--- | ---: | ---: |
| 1: Asha borrows DRILL day 0, renews day 1 | due 14 | due 8 |
| 2: Ben borrows DRILL, SAW day 0, returns both day 17 | owes 2000 | owes 1000 |
| 3: Asha borrows DRILL, SAW, then LADDER | 1 ladder left | 0 left |
| 4: Chen borrows SAW day 0, Asha LADDER day 2, list day 12 | Chen, Asha | Asha, Chen |
| 5: Asha pays 1 while owing 0 | `bad amount` | owes -1 |

Complaint 6 is correct: the saw was due on day 7, so `overdue` is the right answer.

## Extra challenge

Log every call, then replay the log to the same state.
