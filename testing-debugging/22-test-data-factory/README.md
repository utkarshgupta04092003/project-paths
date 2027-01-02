# 22. Test Data Factory

Build a factory (code that makes ready-to-use records for tests) for a small library. Tests then state only the details they care about, and never disturb each other.

**Time:** about 6–9 hours

Before you start, you should know functions, maps, lists and how to write a unit test.

## What to build

- `member`, `book` and `loan` calls that store and return a record. An override is a field value given in the call. Any value you give counts, even `0` or empty text.
- IDs look like `M-001`, `B-001`, `L-001`. Each type has a counter starting at 1. A successful call uses one number, even if you gave the ID. Default names and titles use that number. Without an ID override, skip numbers whose ID is taken.
- Defaults: member `name` "Member n", `tags` an empty list; book `title` "Book n", `copies` 1; loan `out` day 10, `due` = `out` + 14, `returned` blank.
- A loan without `memberId` or `bookId` creates that record too, member first.
- `loan.overdue` is a preset with `out` 1 and `due` 5. Overrides beat the preset, and the preset beats defaults.
- Errors: `unknown field`, `duplicate id`, `missing reference` (no such member or book) and `bad dates` (`due` before `out`). A failed call stores nothing and uses no numbers.
- `reset` removes all records and restarts the counters.

## Sample calls

Run these in order on a new factory.

```text
 1 member()
 2 member(name="Ana")
 3 member(id="M-004")
 4 member()
 5 book(copies=0)
 6 loan()
 7 loan(memberId="M-002", out=20)
 8 loan(memberId="M-099")
 9 member(nmae="Bo")
10 loan.overdue()
11 loan.overdue(out=8)
12 loan.overdue(due=1)
13 member(id="M-002")
14 member(name="")
```

## Build and check

1. Calls 1 to 5 give `M-001`, `M-002`, `M-004` (named "Member 3"), `M-005` (named "Member 5") and `B-001` with 0 copies.
2. Call 6 gives `M-006`, `B-002` and `L-001` (due 24). Call 7 gives `B-003` and `L-002` (due 34). Calls 10 and 12 give `M-007`, `B-004`, `L-003` and `M-008`, `B-005`, `L-004`. Call 14 gives `M-009`. Calls 8, 9, 11 and 13 fail with `missing reference`, `unknown field`, `bad dates`, `duplicate id`. Totals: 8 members, 5 books, 4 loans.
3. Write `overdue(today)`: sorted IDs of loans not returned with `due` before `today`. Day 24 gives `L-003, L-004`. Day 25 adds `L-001`. Set `returned` of `L-003` to 6: day 25 gives `L-001, L-004`.
4. Add `vip` to the tags of `M-001`; `M-002` must stay empty. Call `reset` and replay: every record matches the first run. Then write five tests about overdue loans, each building only what it needs. They must pass in forward and reverse order.

## Hints

- Check everything before you store anything, including records you create on the way.
- Ask "was this field given?", not "is this value empty?".

## Extra challenge

Add `loanList(n, overrides)` that creates `n` loans for one shared member, all or nothing.

## Check your findings

| Situation | Right | Wrong |
| :--- | ---: | ---: |
| `book(copies=0)` | 0 copies | 1 copy |
| `member(name="")` | empty name | "Member 9" |
| Tags of `M-002` after editing `M-001` | empty | `vip` |
| Failed call 8 | nothing stored | an extra book |
| First member after `reset` | `M-001` | `M-010` |
