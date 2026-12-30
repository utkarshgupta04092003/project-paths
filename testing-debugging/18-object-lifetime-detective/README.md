# 18. Object Lifetime Detective

Find why a document viewer keeps closed documents in memory. Such leaks make a long-running app slower until it has to be restarted.

**Time:** about 10–15 hours

Before you start, you should know object references, lists, maps and graph walking (following links from one item to the next without going round for ever).

## What to build

- The viewer below. Give each new document object its own serial number.
- A tracer. Start at the roots (things the app always keeps: `open`, `listeners`, `cache`, `timers`, `lastError`) and follow every reference. It lists each reachable document once, as ID and serial number.
- For any document, the tracer also lists every place that refers to it directly.
- A closed document must not be reachable. Closing it also breaks its parent and child links. Other documents stay.
- Opening an open ID does nothing. Closing an unknown ID gives `not open`.
- `lastError` may remember an ID, not a document.
- The preview cache holds at most 3 documents and drops the oldest.

## Sample code

A test links each child once, and uses only open documents.

```text
open = {}; listeners = []; cache = []; timers = {}; lastError = none

openDoc(id):
    d = new Doc(id, parent = none, children = [])
    open[id] = d
    add d to listeners
    timers[id] = d            // autosave timer
link(a, b):
    open[b].parent = open[a]
    add open[b] to open[a].children
preview(id):
    remove open[id] from cache if present
    add open[id] to the end of cache
    if length(cache) > 3: remove the first
fail(id):
    lastError = {message: "render failed", doc: open[id]}
close(id):
    if id not in open: return "not open"
    delete open[id]
```

## Build and check

1. Build the viewer and tracer. Open A, B, C; `link(A,B)`; preview A; `fail(C)`. Reachable: A, B, C.
2. Call `close(A)`. A is still reachable, with 4 direct references: `listeners`, `timers`, `cache` and B's `parent`.
3. Remove those references in `close`, one at a time. A stays reachable until the fourth fix. Then B and C remain. Now `close(C)`: C is still held by `lastError`. After fixing that, only B is reachable.
4. Call `openDoc(B)` again: there is still one object. Then for `i` from 1 to 100, open `T` plus `i`, preview it and close it. Only B is reachable, `listeners` and `timers` hold one entry each, and `cache` is empty. In a new viewer, open and preview P, Q, R, S: the cache holds Q, R, S.

## Hints

- One forgotten reference is enough to keep a whole object.
- A link between two documents points in both directions.

## Extra challenge

Take a heap snapshot (your language tool's list of objects in memory) before and after step 4. Compare the document counts with your tracer, and explain any difference.

## Check your findings

Each row starts with a new viewer and the original code.

| Calls | Right reachable | Wrong reachable |
| :--- | ---: | ---: |
| `openDoc(A)`, `close(A)` | none | A |
| `openDoc(A)`, `preview(A)`, `close(A)` | none | A, also from `cache` |
| `openDoc(A)`, `openDoc(B)`, `link(A,B)`, `close(B)` | A | A and B |
| `openDoc(A)`, `fail(A)`, `close(A)` | none | A, also from `lastError` |
| `openDoc(A)`, `openDoc(A)` | one object | two objects |

The causes: `close` leaves listeners, timers, cache entries and links; `fail` keeps the object; and `openDoc` makes a second copy.
