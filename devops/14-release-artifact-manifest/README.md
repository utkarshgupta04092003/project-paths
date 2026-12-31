# 14. Release Artifact Manifest

Build a release tool that packages an app once and moves that exact package through development, staging (a practice copy) and production (the real one). It helps a team know that what they tested is what users get.

**Time:** about 10–14 hours

Before you start, you should know how to create and unpack archive files (many files packed into one), compute a SHA-256 digest (a fingerprint of data), and read and write JSON.

## What to build

- `build` packs a folder into one archive. The same files and contents give byte-identical archives, even if file times differ.
- `publish <version> --build <id>` stores it in a registry folder with a manifest (a description file): version, build ID, archive digest and each file's digest. The same bytes again report `already published` and change nothing. Different bytes under an existing version are rejected.
- `promote <version> <env>` copies the registry's archive into `dev`, `staging` or `prod`, never rebuilding. It first checks that the manifest exists and the digest matches.
- `check <env>` unpacks and tests what is there: `version.txt` equals the release version, and every menu line has a name and a whole price above 0. The result is saved for that digest.
- Staging requires a passed check in dev. Prod requires a passed check in staging.
- `rollback <env>` restores the version that was there before the current one, with the same integrity checks. A second rollback therefore goes back again.
- `verify <version>` checks the stored copy. `history <env>` lists every successful promotion and rollback. Refused actions change nothing.

## Sample files

The folder holds `version.txt` containing `1.0.0`, `about.txt` with any sentence, and `menu.csv`:

```text
tea,20
coffee,30
samosa,15
idli,40
dosa,60
vada,25
juice,50
lassi,45
poha,35
toast,30
```

| Release | Change from 1.0.0 |
| :--- | :--- |
| 1.1.0 | `version.txt` is `1.1.0`, tea costs 22 |
| 1.2.0 | `version.txt` is `1.2.0`, tea has no price |

## Build and check

1. Build 1.0.0 twice, changing a file's modification time in between: equal digests. Publish with `B1`, then again with `B2`: `already published`, and the manifest still says `B1`. Set tea to 22 without changing the version, build and publish: rejected. Set tea back to 20.
2. Promoting 1.0.0 straight to staging is refused. Promote to dev, check, promote to staging, check, promote to prod. All three copies match the manifest's digest.
3. Take 1.1.0 the same way to prod. Publish 1.2.0 and promote it to dev. Its check fails, and staging refuses it. Staging and prod stay at 1.1.0.
4. Roll back prod: 1.0.0, with its original digest. Roll back again: 1.1.0. History shows 1.0.0, 1.1.0, 1.0.0, 1.1.0. Change one byte of the registry's 1.0.0 archive: `verify` fails, and another rollback is refused, leaving 1.1.0. Delete the 1.1.0 manifest: promoting 1.1.0 to dev is refused.

## Hints

- Archive formats store more than file contents, such as times, order and owners.
- A passed check belongs to some exact bytes, not only to a version name.
- What could a crash halfway through a copy leave behind?

## Extra challenge

Sign each manifest with a private key, and refuse promotion when the signature does not match.
