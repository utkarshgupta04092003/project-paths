# 32. Graph Question Assistant

Build an assistant that explains how two fictional places or organizations are connected, using a graph (items joined by named links). It helps a new student see which saved facts join them.

**Time:** about 7–10 hours

Before you start, you should know how to store a list of items and links, find a shortest path (a breadth-first search works), and check named fields from a language model. Any local or hosted model is fine.

## What to build

- Ask the model to read a question into `kind` (`connection` or `other`), `from`, and `to`. Code matches names, ignoring letter case and a leading "the".
- Code finds the path with the fewest links. Links can be followed either way. For a tie, compare the node IDs along each path from the start; the smaller ID at the first difference wins.
- Ask the model for `sentences`, each with `text` and `link_id`: one per link, in path order.
- Check that the link IDs equal the path. Each sentence must name both ends of its link and no other node. Keep the link's direction.
- Report `unknown_name` for a missing item and `no_path` for unconnected items. For `other`, say the graph cannot answer. For the same item twice, ask for two different ones. None of these calls the explanation step.
- Do not send a blank question to the model. If a reply fails a check, retry once, then show the stored path without prose.

## Sample graph

| Node ID | Name |
| :--- | ---: |
| N1 | Garden Club |
| N2 | Hall A |
| N3 | North Campus |
| N4 | Seed Library |
| N5 | Green House |
| N6 | Chess Circle |
| N7 | Hall B |

| Link ID | From | Link | To |
| :--- | ---: | ---: | ---: |
| E1 | N1 | meets at | N2 |
| E2 | N2 | is in | N3 |
| E3 | N6 | meets at | N7 |
| E4 | N1 | runs | N4 |
| E5 | N4 | is housed in | N5 |
| E6 | N5 | is in | N3 |

Add this later: **E7:** N1, stores tools in, N5.

## Build and check

1. Ask "How is the Garden Club connected to North Campus?" Expect E1 then E2. The route through E4, E5, and E6 is longer.
2. Add E7 and ask again. Two paths now have two links. Expect E1, E2, because N2 comes before N5. Remove E1 and ask again: expect E7, E6.
3. Ask about "Robot Club" and North Campus: expect `unknown_name`. Ask about Garden Club and Hall B: expect `no_path`. Ask "How many members does the Garden Club have?": expect `other` and no number.
4. Restore E1, keeping E7. Feed your validator a made-up explanation for step 1 that cites E4, then one whose E2 sentence also mentions Green House. Check that both are rejected.

## Hints

- The model reads the question and writes sentences. It never chooses the path.
- Test path finding without any model first.

## Extra challenge

Offer a short view (names only) and a detailed view (one sentence per link) of the same path.
