# 16. Village Cable Planner

Build a tool that plans the cheapest cables to connect villages, reusing cables already in the ground. It helps a district office spend less and see who cannot be reached.

**Time:** about 8–12 hours

Before you start, you should know graphs (points joined by lines), sorting and union-find (a structure that tracks which items share a group).

## What to build

- Read village names and possible cables. Each cable joins two villages and has a whole cost, or is marked `laid` (already built, free to use).
- `plan` lists new cables, their total cost and the connected groups. Connect as many villages as the cables allow, at lowest total cost.
- Laid cables are all kept, joined in the order given. One that joins two villages already joined is reported as `spare`.
- Between equal costs, try first the pair whose names come first in the alphabet (smaller name of the pair, then the other).
- `limit N` forbids new cables costing more than N.
- Reject a cable that uses an unknown village or joins a village to itself.
- Sort the cables once. Use your own union-find, with at most 2 group lookups per cable. Lookups made only to list the groups do not count.

## Sample data

Villages: Arun, Bela, Chir, Devi, Ekta, Fulu, Gopi, Hira, Indu, Jamu, Kesu, Lota.

```text
Arun-Bela 4      Arun-Chir 4      Bela-Chir 4      Bela-Devi 7
Chir-Devi 6      Chir-Ekta 9      Devi-Ekta laid   Devi-Fulu laid
Ekta-Fulu laid   Ekta-Gopi 6      Fulu-Gopi 6      Fulu-Hira 12
Gopi-Hira 10     Hira-Indu laid   Gopi-Indu 11     Jamu-Kesu 5
```

## Build and check

1. Load the data and join the laid cables. `Ekta-Fulu` is spare. Before adding new cables there are 9 groups.
2. Run `plan`. New cables: Arun-Bela, Arun-Chir, Jamu-Kesu, Chir-Devi, Ekta-Gopi, Gopi-Hira. Total 35. There are 3 groups: the nine villages Arun to Indu, then Jamu and Kesu, then Lota alone.
3. Write a slow version that tries all 4096 sets of the 12 new cables and keeps those with the fewest groups. The cheapest cost 35, and exactly 6 sets have that cost.
4. With `limit 9`, the total is 25 and there are 4 groups. Without the limit: adding `Indu-Kesu 8` gives total 43 and 2 groups. Remove that cable, then remove laid `Hira-Indu`: the total is 46 and there are 3 groups. Finally, generate a ring of villages `V00001` to `V10000`, each joined to the next and the last to the first, all cost 1. The total is 9999, the only unused cable is `V09999-V10000`, and lookups are at most 20000.

## Hints

- What should happen before the cheapest new cable is even considered?
- A cable is useless when both ends are already connected some other way.

## Extra challenge

For each chosen cable, find the extra cost of the best plan if that cable cannot be built.
