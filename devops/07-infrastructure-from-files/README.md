# 07. Infrastructure from Files

Build a tool that reads a file describing which services should run, then makes your computer match it. It helps a team rebuild the same setup without manual steps.

**Time:** about 12–18 hours

Before you start, you should know how to start and stop background processes, read JSON, and save state between command runs.

## What to build

- A file lists services, each with a `name`, `port` and `message`. Each service is a process running the sample app, with its config in `out/<name>/config.json`.
- `plan` changes nothing. It prints actions and counts: **create** (new name or dead process), **update** (message or config file differs), **replace** (port differs: restart once), **delete** (name removed).
- `apply` does deletes first, then the rest. Updates keep the same process. It saves only what succeeded in a state file, and exits with a failure code if anything failed.
- `destroy` removes only what the tool created.
- Reject the whole file, changing nothing, for empty names or messages, repeated names or ports, or ports outside 1024–65535.
- Only one `apply` or `destroy` may run at once; another fails with `locked`. Test option `--hold 10` keeps the lock for 10 extra seconds.

## Sample app and files

`GET /` returns `{"name": "...", "message": "..."}`, reading the config file on every request.

| Version | Services (name, port, message) |
| :--- | :--- |
| v1 | web 7001 `hello`; api 7002 `ready` |
| v2 | web 7001 `hello again`; api 7003 `ready`; docs 7004 `read me` |
| v3 | web 7001 `hello again`; help 7004 `read me` |

## Build and check

1. Create `out/keep.txt`. Plan v1: create 2, others 0, and nothing listens. Apply it. Apply again: all counts 0 and the same process IDs.
2. Plan v2: create 1, update 1, replace 1, delete 0. Apply. Web keeps its process ID and says `hello again`. Port 7003 answers and 7002 refuses. Docs answers on 7004.
3. Kill web by hand and change the docs config message to `hacked`. Plan v2: create 1, update 1, replace 0, delete 0. Apply: both show the file's messages. Run `apply --hold 10`; a second apply reports `locked`.
4. Plan v3: create 1, update 0, replace 0, delete 2. Apply. A file with two services on 7001 is rejected, and web and help still answer. Occupy port 7005 with another program. Add blog 7005 `news` to v3 and apply: it fails, and blog is not saved. Free the port and apply: create 1. Destroy: delete 3, ports 7001, 7004 and 7005 refuse, and `keep.txt` remains. Plan the same file: create 3.

## Hints

- Compare three things: the file, the saved state and what is really running.
- A port that answers may belong to someone else. Check who replied.
- A saved process ID alone may not prove it is your process.

## Extra challenge

Let a service name others it depends on, and start them in a valid order.
