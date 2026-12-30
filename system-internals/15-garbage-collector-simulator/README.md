# 15. Garbage Collector Simulator

Build a simulator of garbage collection (automatic freeing of unused objects) with young and old generations. It helps programmers see why memory is kept or freed.

**Time:** about 13–18 hours

Before you start, you should know directed graphs and graph search.

## What to build

- The heap holds 100 units. `new ID SIZE` creates a young object of age 0 and makes it a root (a starting point that is always alive). `drop ID` and `root ID` remove or add a root.
- `set X.f Y` stores a strong reference in field f; `weak X.f Y` stores a weak one, which does not keep Y alive. `null` empties a field.
- `full` keeps everything reachable from roots by strong references and frees the rest. Ages do not change.
- `minor` frees only young objects. Every old object counts as alive, so the search starts from young roots and from strong references in old objects. Surviving young objects gain 1 age; at age 2 they become old.
- After either collection, empty every surviving weak field that pointed to a freed object.
- If `new` does not fit, run `minor`; if still no room, run `full`; then print `out of memory` and create nothing.
- Print `minor: scanned= freed= promoted= cleared=` or `full: freed= cleared=`. `scanned` lists old objects that held a strong reference to a young object when the collection began. Sort lists alphabetically, comma separated; `-` if empty.
- Errors: `no such object` (unknown or freed), `id in use` (ever used), `invalid size` (below 1). They change nothing.

## Sample script

Every size is 10 unless written. Read each line left to right.

```text
new A; new B; new C
set A.x B; set B.x C; set C.x B; drop B; drop C
new D; new E; set D.x E; set E.x D; drop D; drop E
new F; weak F.w D; set F.x C
minor                                        (M1)
new G; set B.y G; drop G
minor                                        (M2)
new H; set C.y H; drop H; drop F
new I; set F.y I; drop I
new J; weak A.w J; drop J
minor                                        (M3)
full                                         (F1)
minor                                        (M4)
```

## Build and check

1. M1: `scanned=- freed=D,E promoted=- cleared=F.w`. Used: 40.
2. M2: `scanned=- freed=- promoted=A,B,C,F cleared=-`. M3: `scanned=B,C,F freed=J promoted=G cleared=A.w`. Used: 70.
3. F1: `freed=F,I cleared=-`. M4: `scanned=C freed=- promoted=H cleared=-`. Used: 50.
4. Continue: `new K 30`, `drop K`, `new L 30` runs a minor freeing K. Then `set A.y L`, `drop L`, `minor`, `minor`: both scan A, and the second promotes L. `set A.y null`, `new M 30`: a minor frees nothing, then full frees L. `new N 30`: both free nothing, `out of memory`, used 80. Separately, with capacity 200000, create objects 1–100000 of size 1, link each to the next, and drop all but 1. `full` frees 0; after `drop 1` it frees 100000 without crashing.

## Hints

- Mark an object before adding its children to your to-do list.
- Avoid deep recursion.

## Extra challenge

Keep the list of old-to-young references up to date inside `set`, instead of scanning all old objects.
