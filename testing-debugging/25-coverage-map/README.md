# 25. Coverage Map

Build a tool that records which paths your tests take through a ticket price function and shows what they never reach. It helps a team see where to write the next test.

**Time:** about 8–12 hours

Before you start, you should know `if` statements, loops, `and`/`or`, unit tests and saving data to a file.

## What to build

- A decision is an `if` or a loop. Each `if` has outcomes `true` and `false`, even without `else`. The loop has `enter` and `skip`.
- A part is one side of `and` or `or`. It also has `true` and `false`. A part that is not evaluated records nothing.
- Add a recording call by hand around each decision and part. It returns the value unchanged and must not evaluate anything twice.
- Report covered and missed outcomes, such as `D1 true`, with separate totals for decisions and parts.
- You may mark an outcome unreachable, with a reason. It leaves the total. If a test reaches it, report an error.
- Save each run to a file and merge files. An unknown ID is an error.

## Sample code

`day` is text and `member` is yes or no. The loop runs `seats` times.

```text
price(age, member, day, seats):
D1  if seats < 1 or seats > 6: return "bad seats"   parts C1, C2
    p = 10
D2  if age < 12: p = 6
    else:
D3      if age >= 65: p = 7
D4  if day == "tue" and not member: p = p - 2       parts C3, C4
D5  if member: p = p - 1
    total = 0
D6  repeat seats times: total = total + p
D7  if total > 30: total = total - 3
    return total
```

| Test | age | member | day | seats | Result |
| :--- | ---: | ---: | ---: | ---: | ---: |
| T1 | 30 | no | mon | 2 | 20 |
| T2 | 8 | no | tue | 1 | 4 |
| T3 | 70 | yes | tue | 5 | 30 |
| T4 | 30 | no | mon | 0 | bad seats |
| T5 | 30 | no | mon | 7 | bad seats |
| T6 | 40 | yes | mon | 4 | 33 |

## Build and check

1. Record T1. Mark `D6 skip` unreachable. Decisions: 7 of 13. Parts: 3 of 8.
2. Merge T2 and T3. Decisions: 11 of 13, missing `D1 true` and `D7 true`. Parts: 6 of 8, missing `C1 true` and `C2 true`.
3. Merge T4: 12 of 13 and 7 of 8. Then T6: 13 of 13, but `C2 true` is still missed. T5 completes the parts.
4. Find the smallest set of the six tests that keeps all 21 outcomes: T2 to T6. Then change `age >= 65` to `age > 65` and run all six. Every test passes with full coverage. Write the test that catches it.

## Hints

- `seats < 1` being true means `seats > 6` is never asked.
- To find a small test set, first look for outcomes that only one test reaches.

## Extra challenge

Print the function with a mark beside each decision: both outcomes, one, or none.

## Check your findings

| Question | Right | Wrong |
| :--- | ---: | ---: |
| `C4` recorded in T1 | no | yes |
| `D3` recorded in T2 | no | `false` |
| `D6 skip` | unreachable | missed forever |
| Full coverage means correct | no | yes |

Explain why `D6 skip` cannot happen. The age boundary test is `price(65, no, mon, 1)`, which returns 7.
