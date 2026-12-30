# 12. Image Size Budget

Build a checker that fails a container image (the saved package a container starts from) when it is too big or carries files it should not. It helps a team stop images from slowly filling up.

**Time:** about 9–13 hours

Before you start, you should know how to write an image build file, run containers, and read archive files (many files packed into one) in code.

## What to build

- A tiny app answers `GET /health` with `ok` and `GET /has?word=W` with `{"found": true}` or `false`, ignoring case. It reads `/app/data/words.idx`.
- A build step makes `words.idx` from `words.txt`: trim spaces, make lower case, drop blank lines and repeats, sort, and end each word with one newline byte. The step must also read `cache.bin`, and fail without it.
- A command `check <image> <base>` reads the image's layers (the file changes saved by each build step). Save the image as an archive to read them. Count only layers that are not in the base image.
- Report **added bytes**: the total size of all files in those layers, before compression. Report **wasted bytes**: files in those layers that a later layer deletes or replaces.
- Fail if any of those layers holds `cache.bin`, `words.txt` or `secret.key`, even if later deleted.
- Fail if the final filesystem lacks `/app/data/words.idx`.
- Fail if added bytes exceed a saved reference by more than 1,048,576. Exactly that much is allowed.
- Print every failure, not only the first. Exit with code 0 for pass and 1 for fail.

## Sample files

`words.txt`:

```text
Apple
mango
apple
 Kiwi 
banana

MANGO
cherry
kiwi
fig
banana
date
```

Make `cache.bin` with exactly 5,242,880 bytes of the letter `x`. Put `do-not-ship` in `secret.key`.

Use one base image, pinned to an exact version, for every stage of every image:

| Image | How it is built |
| :--- | :--- |
| A | One stage: copy the whole folder, then run the build step |
| B | Like A, then a later step deletes the three forbidden files |
| C | Two stages: build in the first, copy only what the app needs into the second |
| D | C plus one step that copies in `cache.bin` |
| E | C plus one file of exactly 1,048,576 bytes |
| F | C plus one file of exactly 1,048,577 bytes |

## Build and check

1. Run the build step outside a container. `words.idx` is exactly 40 bytes: `apple`, `banana`, `cherry`, `date`, `fig`, `kiwi`, `mango`. `Kiwi` is found and `grape` is not. Without `cache.bin` the step fails.
2. Build A, B and C. All three answer `ok`. Save C's added bytes as the reference; C passes.
3. Check A and B. Each fails, naming all three forbidden files and the budget. B's final filesystem has none of them, yet it wastes at least 5,242,880 bytes.
4. Build D, E and F straight after C, so C's steps are reused from the build cache. D has exactly 5,242,880 added bytes more than C and fails on `cache.bin` and budget. E passes. F fails on budget only.

## Hints

- A later layer records a deletion as a special marker file. Look for names starting `.wh.`.
- What do the file list and the config file inside the saved archive tell you about layer order?
- File sizes inside a layer are not the size of the layer's archive.

## Extra challenge

Print the five largest added files and which build step introduced each.
