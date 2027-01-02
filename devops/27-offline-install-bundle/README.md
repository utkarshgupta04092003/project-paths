# 27. Offline Install Bundle

Build a package and installer that set up two services on a machine with no internet. It helps a team deliver software to a closed site and know that nothing is missing or changed.

**Time:** about 14–20 hours

Before you start, you should know how to run local web services, compute SHA-256 digests (fingerprints of data) and package your language's libraries. A container started with networking switched off makes a good clean machine.

## What to build

- `pack <version>` makes a bundle folder: both services, every library they need (use at least one third-party library), data, and a manifest. The manifest lists the version, required platform and runtime version, and each file's path, size and digest.
- `install <bundle>` first checks everything, and reports every fault: `missing`, `changed`, `unexpected` (a file not listed), `bad path` (points outside the bundle, so it is not opened) or `unsupported` (wrong platform or runtime). Any fault means nothing is copied or started.
- Then it copies to a new version folder, stops the old services, starts `store` before `api`, and waits for both `/health` checks. Only then is that version current.
- A failed start or health check stops the new services, removes the new folder and restarts the old version, if any.
- Site settings live outside version folders and are never overwritten.
- `rollback` starts the previously current version. Installing the current version reports `already installed`.

## Sample app

`store` (port 7101) reads `prices.csv`. `api` (port 7102) asks `store` and answers `GET /total` with `items`, `total` and `version`. The bundle also holds an empty file, `notes.txt`.

```text
nail,2
screw,3
bolt,5
nut,1
hinge,12
latch,9
hook,4
rope,20
glue,15
tape,7
```

Version 1.1.0 changes `rope` to 25. Version 1.2.0 is like 1.1.0, but its `api` exits during startup.

## Build and check

1. Pack 1.0.0. Install it on a clean machine with networking off and none of the libraries installed. `/total` gives 10, 78, 1.0.0, and `notes.txt` arrives empty.
2. On another clean machine, try damaged copies: delete one library file; change `nail,2` to `nail,3`; add `extra.txt`; add a manifest entry `../out.txt`; require a runtime that does not exist. Each names its fault. Apply the first two together: both are reported. No attempt leaves a copied file or a listening port.
3. On the first machine, set the `api` port to 7200 in the site settings. Install 1.1.0: port 7200 gives 10, 83, 1.1.0. Installing it again says `already installed`. Install 1.2.0: it fails, and 1.1.0 answers again.
4. Add a switch that kills the installer after copying and use it with 1.2.0. 1.1.0 stays current. The next command removes that half-installed folder. `rollback` gives 10, 78, 1.0.0 on port 7200. Stop your services, occupy 7101 with another program and install 1.1.0: it fails, and 1.0.0 stays current.

## Hints

- A clean machine finds the dependencies you forgot you had.
- A health answer can come from the old process, or from a stranger. Check who replied.
- What single change makes a version current?

## Extra challenge

Sign the manifest on the packing machine and verify it with a public key during installation.
