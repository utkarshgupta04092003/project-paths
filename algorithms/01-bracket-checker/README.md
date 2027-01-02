# 01. Bracket Checker

Build a tool that checks the brackets, quotes and comments in a text file and points to the first mistake. It helps anyone who edits settings files or code by hand.

**Time:** about 4–6 hours

Before you start, you should know how to write functions, loop over the characters of a text, and add or remove items at the end of a list.

## What to build

- Read a file and print `ok` (also for an empty file) or `line L column C: message` for the first mistake. Lines and columns start at 1. Every character, spaces too, is one column.
- Keep a stack: a list where you add and remove only at the end. Each `(`, `[` or `{` goes on it. A `)`, `]` or `}` must match the last one still open.
- A closer with nothing open is `unexpected )`. A wrong closer is `mismatch ] for ( at line L column C`. Both use the closer's position.
- `"` or `'` starts a quote, which the same character ends. Inside it, ignore brackets and comments, and a backslash makes the next character ordinary. A line ending inside a quote is `unclosed quote`, at the opening quote.
- `//` hides the rest of its line. `/*` hides everything up to the next `*/`, even over many lines. A file ending inside it is `unclosed comment`, at the `/*`.
- If the file ends with brackets open, report the latest one still open: `unclosed {`.

## Sample files

Type each block into its own file. `j.txt` is empty.

```text
a.txt:
total = (price[0] + tax) * {rate}
note("smile :) now")
// a ) in a comment
/* and ] here,
   over two lines */

b.txt:
list = [1, 2, (3 + 4]

c.txt:
ok()
  }

d.txt:
call(a, {b: [c]
next()

e.txt:
x = "abc (
y = )

f.txt:
say("he said \"hi)\" ok") ]

g.txt:
a(b) /* c(

h.txt:
url = "http://a.test/(" )

i.txt:
{ // }
]
```

The lines such as `a.txt:` are names, not file content.

## Build and check

1. Handle brackets only. `b.txt`: line 1 column 21, mismatch `]` for `(` at line 1 column 15. `c.txt`: line 2 column 3, unexpected `}`. `d.txt`: line 1 column 9, unclosed `{`.
2. Add quotes. `e.txt`: line 1 column 5, unclosed quote. `f.txt`: line 1 column 27, unexpected `]`.
3. Add comments. `a.txt` and `j.txt` are `ok`. `g.txt`: line 1 column 6, unclosed comment. `h.txt`: line 1 column 25, unexpected `)`. `i.txt`: line 2 column 1, mismatch `]` for `{` at line 1 column 1.
4. Write a slow checker for bracket-only text: find the first neighbouring pair `()`, `[]` or `{}`, delete it, and start again. Count neighbour checks. Count stack adds and removes in your fast one. On 1000 `(` then 1000 `)`: 500500 checks against 2000 stack actions. Your goal is never more stack actions than brackets.

## Hints

- Your program is always in one of four places: normal text, a quote, a line comment or a block comment.
- Store each opener together with its line and column.

## Extra challenge

Print the faulty line with a `^` under the column.
