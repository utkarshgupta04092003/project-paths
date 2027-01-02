# 19. Distance Vector Routing Simulator

Build a simulator of routers that find paths by telling their neighbours the distances they know. It shows how good news spreads fast and bad news can spread very slowly.

**Time:** about 9–13 hours

Before you start, you should know graphs, dictionaries and the idea of a shortest path.

## What to build

- Each router stores a cost and next hop (the neighbour to use) for every router. Itself costs 0. Others start at 16, which means unreachable.
- Work in rounds. All routers read their neighbours' tables as they were at the start of the round, then update together.
- A new cost is the smallest `link cost + neighbour's cost`, at most 16. On a tie, keep the current next hop if it is among the best, else take the first name alphabetically. Cost 16 has no next hop.
- When a link fails, both ends immediately set routes that used it to 16.
- **Plain** mode shares real costs. **Poisoned reverse** mode tells a neighbour "16" for every route that goes through that neighbour.
- Stop when a round changes no cost or next hop. Report the number of rounds that changed something.
- Reject unknown router names, self links, repeated links and costs outside 1–15.

## Sample networks

Links are `router router cost`.

```text
town: A B 3, A C 1, B C 2, B D 1, C D 5, D E 3
line: A B 1, B C 1
kite: A B 1, A C 1, B C 1, C D 1
```

## Build and check

1. Run `town` in plain mode. It changes in 3 rounds. A's table is:

| To | Cost | Next hop |
| :--- | ---: | ---: |
| B | 3 | B |
| C | 1 | C |
| D | 4 | B |
| E | 7 | B |

E reaches A at cost 7 and C at cost 6, both through D.

2. Let `line` settle, cut B–C, and continue in plain mode. Watch the costs to C. After round 1, A has 16 and B has 3 (through A). After round 2, A has 4 (through B) and B has 16. The bounce continues. There are 14 changing rounds before both stay at 16.
3. Repeat `line` with poisoned reverse from the start. After the cut, both reach 16 in 1 changing round.
4. Let `kite` settle with poisoned reverse, then cut C–D. Costs to D, written A, B, C, are: round 1: 3, 3, 16; round 2: 16, 16, 4 (C through A); round 3: 16, 5, 16; round 4: 6, 16, 16. All reach 16 after 14 changing rounds. Poisoned reverse stops loops between two routers, not this loop of three. In plain mode, round 1 gives 3, 3, 3, and it also takes 14 changing rounds.

## Hints

- Build all new tables separately, then replace the old ones.
- Print one destination's costs each round. The loop becomes easy to see.
- "Changed" compares a router's table before and after the round.

## Extra challenge

Add triggered updates: a router shares a worse route at once, before the next normal round. Predict what happens to `kite`, then test it.
