# 19. Dependency Trust Report

Build a release check for the outside packages an app uses. It helps a team see which part is risky, how it got in, and whether to block the release.

**Time:** about 12–17 hours

Before you start, you should know package dependencies, JSON, graph searching and file hashes (fingerprints).

Everything is a small made-up file; install and run none of it. Use a vetted library for SHA-256.

## What to build

- Read a CycloneDX JSON SBOM (a standard list of software parts), including its dependency links.
- Also read a manifest (the app's direct dependencies), policy, package files, advisories (known problems) and evidence. Evidence stands in for a provenance verifier (a tool checking where a package was built): name, version, hash, `pass` or `fail`.
- Block: `missing-component` (in manifest, absent from SBOM), `source-not-allowed`, `version-not-exact` (not three numbers), `digest-mismatch` (file differs from SBOM hash), `unverified` (no passing evidence for that name and version), `evidence-mismatch` (passing evidence has a different hash from the SBOM) and `advisory-high`.
- Warn: `advisory-low` and `unlisted` (unreachable from the app).
- "Below" versions compare numbers part by part.
- An exception may turn one `advisory-high` into an accepted warning through a stated date. It cannot excuse other findings. Tests set the date.
- Sort findings by name, then code, with the shortest path from `app` if one exists. Break path ties by names. Exit 1 if blocked, 0 if not, 2 if input cannot be read.

## Sample release

Manifest: `core 1.2.0`, `ui 2.0.0`, `report 3.1.0`, `print 1.0.0`. Only `registry-main` is allowed. Do not apply the block or warning rules to `app` itself. For each SBOM part except `app`, make a file containing `name version` (for example `core 1.2.0`) and record its hash. Store its source as a component property named `source`.

| Part | Version | Source | Depends on | Evidence |
| :--- | ---: | ---: | ---: | ---: |
| app | 1.0.0 | own | core, ui, report | not checked |
| core | 1.2.0 | registry-main | logfmt | pass |
| ui | 2.0.0 | registry-mirror | icons, core | pass |
| report | 3.1.0 | registry-main | chart, dates | fail |
| logfmt | 1.0.4 | registry-main | none | pass |
| icons | 0.9.0 | registry-main | none | pass |
| chart | 4.2 | registry-main | none | pass |
| dates | 2.0.9 | registry-main | tz | pass |
| tz | 2025.1.0 | registry-main | none | none |
| extra | 1.0.0 | registry-main | none | pass |

Make `app` the SBOM's main component. Advisories: core below 1.2.0, high; icons below 0.10.0, low; dates below 2.1.0, high.

## Build and check

1. Print the nine parts besides `app`, with paths. core is `app > core`; tz is `app > report > dates > tz`; extra has none.
2. Apply rules. Blocks: chart version, dates advisory, print missing, report unverified, tz unverified, ui source. Warnings: extra unlisted, icons advisory. core is clean. Exit 1.
3. Add exceptions for dates advisory and ui source, both until 2026-06-30. On that day dates only warns, while ui still blocks. On July 1, dates blocks again.
4. Make a fixed copy: change ui's source to `registry-main`; give report and tz passing evidence; change chart to 4.2.0 and dates to 2.1.0 with new files and evidence; remove print and extra. Only the icons warning remains; exit 0. Add one letter to core's file: `digest-mismatch`, exit 1. Restore it, then change one character of logfmt's evidence hash: `evidence-mismatch`, exit 1.

## Hints

- Separate reading inputs, walking the graph and applying rules.
- Search level by level for shortest paths.

## Extra challenge

Compare two releases and list new, removed and changed parts.
