# 11. Multi-Service Local Stack

Run a tiny API and a database as a repeatable local stack.

**Time:** about 6–9 hours

Before you start, you should know containers and environment settings.

## What to build

- Use service names for internal connections.
- Expose only the API port on the host.
- Wait for a database readiness signal.
- Mount data storage separately from containers.

## Sample fixture

API stores one counter keyed by demo; database starts empty and reports ready after an explicit fixture signal. Increment the counter twice.

## Build and check

1. Start before the signal and verify the API waits and its health reports unready.
2. Signal database readiness and see the counter start at 0.
3. Increment twice, recreate only the API, and read 2.
4. Recreate the database with its volume and read 2. Review port mappings to confirm only the API is published.

## Hints

- Compose readiness checks around observable service behavior.

## Extra challenge

Add a development profile with a stub database.
