# 12. Family Tree Queries

Build a tool that answers family questions: who are my ancestors, who are my descendants, and whom do two people have in common. It helps someone researching a family history, here a made-up one.

**Time:** about 8–12 hours

Before you start, you should know joins and recursive queries (queries that repeat a step on their own earlier results).

## What to build

- Store people and parent-to-child links. Refuse a link with an unknown person, a link from a person to themself, a repeated link, or a third parent for one child.
- List a person's ancestors once each, with the shortest distance (parent is 1) and the number of different routes up to them. Sort by distance, then name.
- List descendants the same way, going down, without route counts.
- For two people, find the nearest shared ancestors: those with the smallest sum of the two shortest distances. The two people themselves do not count. List all ties, sorted by birth year, then name.
- A cycle means someone is their own ancestor. Never follow a link to a person already on the current route. Warn and name each link you refused for that reason.
- A person with no relatives gives an empty list. An unknown name gives an "unknown person" message.

## Sample data

Files: [people.csv](people.csv), [parent_edges.csv](parent_edges.csv), [bad_edges.csv](bad_edges.csv).

People (name, birth year): Abe 1925, Ada 1927, Mira 1930, Dot 1950, Ben 1952, Gil 1954, Cora 1955, Ivo 1958, Eve 1975, Finn 1978, Hana 1978, Fay 1990, Jade 2000, Kai 2001, Lia 2024.

| Child | Parents |
| :--- | ---: |
| Ben | Abe, Ada |
| Cora | Abe, Ada |
| Ivo | Abe, Mira |
| Eve | Ben, Dot |
| Finn | Ben, Dot |
| Hana | Cora, Gil |
| Jade | Eve, Ivo |
| Kai | Finn, Hana |
| Lia | Jade, Kai |

## Build and check

1. Load the people and links, then try the bad file. Expect 15 people and 18 links. All 4 bad links are refused, each with its own reason.
2. Ask for Lia's ancestors. Expect 13 rows:

| Distance | Ancestors (routes) |
| :--- | ---: |
| 1 | Jade (1), Kai (1) |
| 2 | Eve (1), Finn (1), Hana (1), Ivo (1) |
| 3 | Abe (4), Ben (2), Cora (1), Dot (2), Gil (1), Mira (1) |
| 4 | Ada (3) |

Abe is at distance 3 through Ivo, although three longer routes also reach him. Abe and Fay have no ancestors. Zed is unknown.

3. Abe's descendants are Ben, Cora, Ivo (1); Eve, Finn, Hana, Jade (2); Kai, Lia (3). Nearest shared ancestors: Jade and Kai give Dot, Ben. Eve and Hana give Abe, Ada. Jade and Fay give none.
4. Add the link `Lia → Abe` (Lia as a parent of Abe). It is accepted. Ask for Lia's ancestors again: the same 13 rows and route counts, plus one warning naming `Lia → Abe`. Ask for Fay: no rows and no warning. Remove the link, restart, and repeat step 2.

## Hints

- Keep the route travelled so far beside each row, so you can see whether a person is already on it.
- Collect all routes first, then reduce them to one row per person.

## Extra challenge

Given two people, print the relationship in words, such as "first cousins". Write down your own rules for half-relatives.
