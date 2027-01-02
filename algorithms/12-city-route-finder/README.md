# 12. City Route Finder

Build a tool that finds the quickest route between two places, even when some roads are closed. It helps delivery riders who need a route they can trust.

**Time:** about 8–12 hours

Before you start, you should know graphs (places joined by lines) and a heap (a structure that quickly gives the smallest item).

## What to build

- Read places and two-way roads, each with a time in whole minutes above 0.
- `route A B` prints the total time and the places in order. `route A A` is time 0 with one place.
- Among equally quick routes, pick the one with fewer roads. If still equal, compare the place names from the start; the first different name that is earlier in the alphabet wins.
- `close A B` and `open A B` change one road. Closing a closed road changes nothing.
- Print `no route`, `unknown place` or `unknown road` when needed.
- Use Dijkstra's method (always extend the best unfinished route next) with your own heap. Count the entries removed from the heap: at most 2 × open roads + 1 per search.

## Sample map

`Ash-Bay 4` means a 4 minute road between Ash and Bay.

```text
Ash-Bay 4     Ash-Cove 2    Cove-Bay 2    Bay-Dell 5
Cove-Elm 8    Dell-Fort 3   Elm-Fort 2    Dell-Glen 6
Fort-Glen 4   Fort-Hill 7   Glen-Isle 3   Hill-Isle 2
Elm-Hill 9    Kite-Lane 1   Ash-Jade 12   Jade-Isle 8
```

## Build and check

1. Load the map and build your heap. `route Ash Bay` is 4 by `Ash, Bay`, not by way of Cove. `route Ash Ash` is 0. `route Ash Kite` is `no route`.
2. Add the tie rules. `route Ash Fort` is 12 by `Ash, Bay, Dell, Fort`. `route Ash Hill` is 19 by `Ash, Cove, Elm, Hill`. `route Ash Isle` is 18 by `Ash, Bay, Dell, Glen, Isle`.
3. Close Dell-Glen: Isle is now 19 by `Ash, Bay, Dell, Fort, Glen, Isle`. Also close Bay-Dell: 19 by `Ash, Cove, Elm, Fort, Glen, Isle`. Also close Fort-Glen: 20 by `Ash, Jade, Isle`. Open all three and the first answer, 18, returns.
4. Write a slow version that tries every route with no repeated place. It must agree for every pair on the sample, with each search removing at most 33 heap entries. Then generate a 50 × 50 grid with places `r00c00` to `r49c49` and 1 minute roads between side by side places. `route r00c00 r49c49` is 98, runs along row `r00` to `r00c49`, then goes down. It removes at most 9801 entries.

## Hints

- What must a heap entry hold so that ties are settled by comparing entries?
- A place can sit in the heap twice. What should happen the second time it comes out?

## Extra challenge

Add one-way roads and `via` routes that must pass through a chosen place.
