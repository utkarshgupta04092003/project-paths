# 20. Stateful Property Test Lab

Test a job queue by running thousands of action sequences against a model: a second, very simple version that is easy to trust. This finds faults that appear only after several actions in a certain order.

**Time:** about 12–18 hours

Before you start, you should know queues (first in, first out), arrays, loops and recursion.

## What to build

- A queue that holds 3 items. `push(v)` returns `ok`, or `full`. `pop()` returns and removes the oldest, or `empty`. `drop(v)` removes the oldest item equal to `v` and returns `ok`, or `missing`.
- A model using a plain list.
- A runner that applies each action to both, from empty. It stops at the first different return value, different contents or error.
- An exhaustive search: every sequence of length 1, then 2, and so on up to 8. Actions are tried in this order: push A, push B, pop, drop A, drop B.
- A random search from a seed (start number), so a run can repeat. Next `x = (x × 37 + 11) mod 101`; the action is number `x mod 5` in the list above, counted from 0. `mod` is the remainder.
- A shrinker. Delete action 1, then 2, and so on. When a shorter sequence still fails, keep it and start again from action 1.

## Sample code with faults

It is a ring buffer: a fixed array used as a circle. Ranges include both ends and may be empty. Reading outside the array is an error.

```text
slots = array of 3; head = 0; count = 0
push(v):
    if count > 3: return "full"
    slots[(head + count) mod 3] = v
    count = count + 1
    return "ok"
pop():
    if count == 0: return "empty"
    v = slots[head]
    head = head + 1
    count = count - 1
    return v
drop(v):
    for i from 0 to count-2:
        if slots[(head+i) mod 3] == v:
            for j from i to count-2:
                slots[(head+j) mod 3] = slots[(head+j+1) mod 3]
            count = count - 1
            return "ok"
    return "missing"
contents(): slots[(head+i) mod 3] for i from 0 to count-1
```

## Build and check

1. Build the model and runner. Seed 1 gives: drop A, push A, push B, push B, drop A, pop. The faulty queue passes it.
2. Run: push B, pop, push A, push B, drop B, push A. It fails at action 5. The shrinker ends with push B, drop B.
3. Search exhaustively. The first failure is push A, drop A. Fix that fault only. The next is push A four times. Fix it. The next is push A, push A, push A, pop, push A, pop, pop, pop.
4. Fix the last fault. No sequence up to length 8 fails. Run 1,000 random sequences of 20 actions with seeds 1 to 1,000: none fails.

## Hints

- Never copy code from the queue into the model.
- Print `head` and `count` when a sequence fails.

## Extra challenge

Add `clear()` to both, and report how often each action appears in your random runs.

## Check your findings

| Sequence | Right | Wrong |
| :--- | ---: | ---: |
| push A, drop A | `ok` | `missing` |
| Fourth push in a row | `full` | `ok` |
| Fourth pop of the step 3 sequence | A | error |

The causes: `drop` never looks at the newest item, `push` tests `>` and not `>=`, and `head` never wraps back to 0.
