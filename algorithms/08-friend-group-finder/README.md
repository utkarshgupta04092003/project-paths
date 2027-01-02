# 08. Friend Group Finder

Build a tool that tracks friend groups as friendships arrive, while keeping rivals apart. It helps an organiser plan teams for a made-up camp.

**Time:** about 6–9 hours

Before you start, you should know functions, lists, maps and how items can form a tree by pointing to a parent.

## What to build

- Use union-find: each person points to a parent, and following parents reaches the group's root. Two people with one root share a group.
- `add NAME` adds a person. `friend A B` joins their groups. `rival A B` says their groups must never join. Any name in these lines is added, even if the line fails.
- Joining a group to itself prints `already together`. A friendship or rivalry with oneself prints `rejected`. A rivalry inside one group prints `too late`.
- A join that would put rivals together prints `refused` and the names of the earliest such `rival` line. It changes no group.
- `same A B`, `size A` and `leader A` answer questions. A leader is the alphabetically first member, which need not be the root. Unknown names print `unknown person`.
- `groups` lists each leader and size, sorted by leader.
- Join the smaller tree under the larger one's root. On equal sizes, A's root stays on top. After a search, point every visited person straight at the root (path compression).

## Sample events

```text
1  add Lia
2  friend Ben Ada
3  friend Cal Dee
4  friend Eli Fin
5  friend Gia Hoa
6  rival Ada Gia
7  friend Dee Ben
8  friend Ada Cal
9  friend Fin Hoa
10 friend Cal Eli
11 friend Ivo Jun
12 friend Kai Kai
13 friend Jun Cal
14 rival Ada Ivo
15 friend Kai Gia
16 rival Kai Lia
17 friend Lia Eli
18 friend Lia Jun
19 friend Hoa Lia
```

## Build and check

1. Run lines 1–5. There are 5 groups. `same Ada Cal` is no, and `size Lia` is 1.
2. Add rivals and run lines 6–9. Line 8 is `already together`. There are 3 groups, `same Ben Cal` is yes and `leader Dee` is Ada.
3. Run lines 10–19. Lines 10 and 19 are refused for Ada and Gia, and line 17 for Kai and Lia. Line 12 is `rejected` and line 14 `too late`. `groups` gives Ada 7 and Eli 5. `same Lia Hoa` is no. `size Zed` is `unknown person`.
4. In a fresh run, make p0 to p1023. For `s` = 1, 2, 4 up to 512, and for `i` = 0, 2s, 4s up to below 1024, run `friend p(i) p(i+s)`. One group remains. Finding p1023's root follows 10 parent links the first time and 1 the second. No search may follow more than 10. A slow version that gives each person a group label, and scans everyone on each join, reads 1047552 labels.

## Hints

- Store the size and leader at the root only.
- Check rivalries by comparing current roots, before changing any parent.

## Extra challenge

Add `since A B`, the line number that first put two people in one group.
