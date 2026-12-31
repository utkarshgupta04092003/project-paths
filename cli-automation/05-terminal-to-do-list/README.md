# 05. Terminal To-Do List

Build a to-do list that runs in the terminal and remembers tasks between runs. It helps people track work without leaving the command line.

**Time:** about 9–14 hours

Before you start, you should know how to store structured data in a file, parse subcommands (words such as `add` that pick an action), and compare calendar dates.

## What to build

- Commands are `todo add TEXT [--due YYYY-MM-DD]`, `todo list [--all]`, `todo done ID` and `todo remove ID [--apply]`. Every command accepts `--file PATH`. A missing file means an empty list.
- Trim task text; it must be 1–100 characters on one line. IDs start at 1 and are never reused. `add` prints `Added ID`; `done` prints `Done ID`, or `Already done: ID` if repeated.
- `list` shows open tasks as `[ ] ID TEXT (due DATE)`, omitting the bracket if undated. Order by date, undated last, ties by ID. `--all` adds done tasks afterwards, by ID, marked `[x]`. With nothing to show, print `No tasks.`
- An open task due before today ends with ` OVERDUE`. `--today DATE` sets "today" for testing.
- `remove` previews with `would remove: ID TEXT`. With `--apply` it prints `Removed ID`.
- Exit with 0 on success; 1 with `No task ID` for an unknown ID; 2 for bad text, date, arguments or an unreadable data file.
- Save safely: write a temporary file, then rename it over the old one. Never overwrite a file you cannot read.

## Sample commands

Run these in order:

```text
todo add "Buy milk" --due 2030-03-05 --file tasks.dat
todo add "Call dentist" --due 2030-03-01 --file tasks.dat
todo add "Read chapter 4" --file tasks.dat
todo add "Pay library fine" --due 2030-03-05 --file tasks.dat
```

## Build and check

Add `--file tasks.dat` to every command below.

1. After the samples, `todo list --today 2030-03-04` prints:

   ```text
   [ ] 2 Call dentist (due 2030-03-01) OVERDUE
   [ ] 1 Buy milk (due 2030-03-05)
   [ ] 4 Pay library fine (due 2030-03-05)
   [ ] 3 Read chapter 4
   ```

2. With today `2030-03-05`, task 1 is not overdue. Run `done 1` twice. Then `list --all --today 2030-03-06` shows tasks 2, 4, 3, 1: tasks 2 and 4 are overdue, and task 1 is last with `[x]`.
3. `done 9` exits with 1. `add "   "` and `add "Test" --due 2030-02-30` exit with 2. Run `remove 4`: nothing changes. Run `remove 4 --apply`, then `add "Water plants"`: it prints `Added 5`.
4. Open a new terminal. `list --all --today 2030-03-06` shows IDs 2, 3, 5, 1. Copy the data file aside, replace its contents with `not a task file`, and run `list`. It exits with 2 and leaves the file unchanged. Restore the copy.

## Hints

- Store the next ID; do not work it out from the remaining tasks.
- Keep task rules separate from argument reading and printing.

## Extra challenge

Add `todo edit ID` to change the text or due date.
