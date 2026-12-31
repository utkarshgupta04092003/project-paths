# 12. Pattern Matcher from a State Machine

Build a small search tool that finds lines and text matching a pattern, like a mini `grep`. It helps people search logs and file lists.

**Time:** about 12–16 hours

Before you start, you should know graphs (points joined by arrows) and how to read a text file.

## What to build

- Turn the pattern into a state machine (states joined by steps), then follow all possible states at once. Do not use a pattern library or try paths one by one with backtracking.
- Text and patterns use printable ASCII (codes 32–126). An atom is an ordinary character, `.` (any one character), an escape, or a class. Escapes are `\` before one of `. * + ? [ ] \`.
- A class such as `[a-z_]` matches one listed character; a leading `^` means "not listed". Inside it, `\` may precede `\ ] - ^`. Reading left to right, item, `-`, item is a range. Any other unescaped `-` is allowed only first or last.
- After an atom, `*` means zero or more, `+` one or more, `?` zero or one. Only one of these per atom.
- Print `invalid pattern` for a misplaced `* + ?`, an unclosed or empty class, a backwards range, a lone `-`, or a bad escape. An empty pattern is valid and matches empty text.
- `match PATTERN FILE` prints the numbers of lines matching as a whole, or `none`.
- `find PATTERN TEXT` prints `start length` for the leftmost match (positions from 0), taking the longest at that start, or `none`.

## Sample file

Save these 16 lines. Line 12 is empty. No line has spaces at its ends.

```text
report.txt
report1.txt
report12.txt
report.txt.bak
Report.txt
notes.md
a.c
abc
ac
abbbc
abbd

aaa
x-y
[draft]
cost $5
```

## Build and check

1. With literals, dot and star: `ab*c` matches lines 8 9 10. `a.c` matches 7 8. `a*` matches 12 13. `report.txt` matches 1.
2. Add `+`, `?` and escapes: `ab+c` gives 8 10; `ab?c` gives 8 9; `\[.*\]` gives 15. `*a`, `a**`, `a+?`, `a\` and `\q` are invalid.
3. Add classes: `report[0-9]*\.txt` gives 1 2 3; `[Rr]eport.*` gives 1 2 3 4 5; `[^.]*` gives 8 9 10 11 12 13 14 15 16; `.*[$].*` gives 16; `x[-z]y` gives 14. `[abc`, `[]`, `[^]`, `[z-a]` and `[a-c-e]` are invalid.
4. Add `find`. `b+` in `abbbc` gives `1 3`; `[0-9]+` in `report12.txt` gives `6 2`; `a*` in `abc` gives `0 1`; `c*` in `abc` gives `0 0`; `b?c` in `abbbc` gives `3 2`; `z` in `abc` gives `none`. Then build by script a pattern of `a?` 30 times followed by `a` 30 times. It matches 30 and 60 letters `a`, but not 29 or 61, each in under one second. `.*.*.*.*.*b` rejects 5000 letters `a` quickly.

## Hints

- Some steps use up no character. After each character, add every state reachable through those.
- Parse the pattern fully before reading any text.

## Extra challenge

Add groups with `( )` and choices with `|`.
