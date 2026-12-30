# 11. Multi-Service Local Stack

Build a tool-lending app made of several services that starts with one command. It helps a new teammate run the whole system without setting up each part by hand.

**Time:** about 8–12 hours

Before you start, you should know how to build a small web API, run containers (sealed boxes that each hold a program), and read and write database records.

## What to build

- One command starts a stack (a group of containers run together): `db` (a database server), `setup` (a job that runs and exits) and `api`. The API reaches the database by its service name, not an IP address.
- Publish only the API, on your computer's port 8080.
- Order matters. `setup` waits until `db` is healthy (it answers a real query). `api` starts only after `setup` exits successfully. The setting `DB_DELAY=15` makes `db` wait 15 seconds before starting.
- `setup` creates the table and loads the CSV file named by `SEED_FILE` (read from your folder, not built into the image). It adds only new IDs and never changes existing rows. An exact repeated row counts once. A blank ID or name, or two different rows with one ID, loads nothing and fails, naming the line.
- `GET /summary` returns `tools`, `lent` and `available`. `POST /tools/{id}/lend` with `{"name":"..."}` and `POST /tools/{id}/return` return 200. A blank name gets 400, an unknown ID 404, and lending a lent tool or returning a free one 409.
- `GET /health` returns 200 while the API runs. `GET /ready` returns 200 only if the database answers, else 503. Without the database, `/summary` returns 503.
- Data lives in a volume (storage that outlives containers). Provide `up`, `down` (keeps data) and `reset` (stops and deletes data).

## Sample data

`tools.csv` (a blank borrower means available):

```text
id,name,borrower
T01,Drill,
T02,Ladder,Meera
T03,Saw,
T04,Sander,
T05,Wheelbarrow,Farid
T06,Hammer,
T07,Hammer,
T08,Pump,
T09,Shears,Meera
T06,Hammer,
T10,Torch,
T11,Rake,
T12,Jack,
```

## Build and check

1. With no stored data, run `up` with `DB_DELAY=15`. While the database waits, the API is not running. Afterwards `setup` has exit code 0, and the summary is 12 tools, 3 lent, 9 available. The container tool lists only port 8080 as published.
2. Lend `T01` to Asha: 200. Lend it again, or lend `T02`: 409. Return `T02`: 200. Return `T03`: 409. Lend `T99`: 404. Lend `T03` with a blank name: 400. Run `down`, add the line `T13,Axe,` to the file, and run `up`. The summary is 13, 3, 10. `T01` is still with Asha and `T02` is still free.
3. Stop only `db`. `/health` gives 200, while `/ready` and `/summary` give 503. Start `db`. Within 30 seconds `/ready` gives 200, without the API restarting. The summary is still 13, 3, 10. Replace only the API container: the same numbers.
4. Run `reset`, remove the `T13` line, and add `T14,Axe,` and `T15,,`. Run `up`: `setup` fails, the API never starts, and no tools are stored. Replace those two lines with `T01,Router,`: it fails the same way. Remove that line and run `up`: the summary is 12, 3, 9.

## Hints

- "The container started" and "the database is ready" are different moments.
- Should the API keep one database connection forever?
- Ask what happens if `setup` runs a hundred times.

## Extra challenge

Add a second API copy behind a single published port, and show that both see the same loans.
