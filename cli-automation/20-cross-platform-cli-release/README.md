# 20. Cross-Platform CLI Release

Package a previously built CLI and test installing it into a disposable directory.

**Time:** about 12–17 hours

Before you start, you should know your language's packaging tools.

## What to build

- Expose a version command and completion for two subcommands.
- Store files in a temporary user-level prefix.
- Test install, upgrade and removal.
- Preserve an explicitly separate user settings directory.

## Sample fixture

Tool fixture versions 1.0 and 1.1. Commands list and export; 1.1 adds status. Settings file contains theme=light.

## Build and check

1. Install 1.0 and check version and completion results for prefix e.
2. Upgrade to 1.1 and check version and completion for prefix s.
3. Confirm settings remain theme=light and only one installed version resolves in the test prefix.
4. Remove the package and verify command lookup fails in the test prefix while the settings file remains.

## Hints

- Test actual command resolution with an isolated PATH.

## Extra challenge

Add a smoke matrix on Windows and Linux.
