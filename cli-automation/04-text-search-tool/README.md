# 04. Text Search Tool

Build a tool that finds lines of text across many files. It helps writers and programmers locate a word without opening each file.

**Time:** about 8–12 hours

Before you start, you should know how to work with strings and bytes, read a file line by line, walk nested folders, and parse options (turn command-line words into settings).

## What to build

- `search TEXT PATH [-i] [-w] [-c]` searches for plain text, not patterns. `PATH` is a file or a folder. Options may be combined.
- `-i` ignores the case of letters A–Z. `-w` accepts a match only if the characters on both sides are not A–Z, a–z, 0–9 or `_`. The start and end of a line also count. If one match on a line fails, check later ones.
- Print `path:line:text`, once per matching line. Line numbers start at 1. LF and CRLF line endings both work, as does a last line without one.
- With `-c`, print `path:count` of matching lines, only for files with at least one.
- In a folder, use relative paths with `/`, sorted by character code. For a single file, print the path as typed. Skip names starting with a dot and binary files (here, any file containing a zero byte).
- Exit with 0 for a match, 1 for no match (print nothing), and 2 for empty search text, a missing path, a missing argument or an unknown option.

## Sample files

`text-sample/fruit.txt`:

```text
Apple pie
banana bread
Pineapple juice
apple, pear and apple
APPLE
```

`text-sample/recipes/soup.txt`:

```text
Tomato soup
add one apple
apple_sauce optional
```

Also create an empty `text-sample/empty.txt`, and `text-sample/data.bin` holding `apple`, one zero byte, then `apple`.

## Build and check

1. Run `search apple text-sample`. Expect exit code 0 and:

   ```text
   fruit.txt:3:Pineapple juice
   fruit.txt:4:apple, pear and apple
   recipes/soup.txt:2:add one apple
   recipes/soup.txt:3:apple_sauce optional
   ```

2. With `-i`, six lines appear, adding `fruit.txt` lines 1 and 5. With `-i -w`, only `fruit.txt` lines 1, 4, 5 and `recipes/soup.txt` line 2 appear. With `-c`, the counts are `fruit.txt:2` and `recipes/soup.txt:2`; with `-i -c` they are 4 and 2.
3. `search soup text-sample/recipes/soup.txt` prints `text-sample/recipes/soup.txt:1:Tomato soup`. Searching `mango` exits with 1. Leaving out the path, or using a missing one, exits with 2.
4. Write a script that makes `big.txt` with lines `line 1` to `line 1000000`. `search 99999 big.txt -c` prints `big.txt:19`. Without `-c`, the first result is `big.txt:99999:line 99999`. Read one line at a time.

## Hints

- Separate "does this line match?" from reading files and printing.
- For `-i`, compare a changed copy but print the original.

## Extra challenge

Add `-C N` to show `N` lines of context around each match, without repeating overlapping lines.
