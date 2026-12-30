# 19. Dependency Trust Report

Check that a fictional release's dependencies and provenance satisfy documented rules.

**Time:** about 12–17 hours

Before you start, you should know package manifests and CI basics.

## What to build

- Parse a standard SBOM format.
- Require an allowed source and exact version for each component.
- Verify provenance using an existing verification tool or use its fixture output.
- Fail if required evidence is missing.

## Sample fixture

Fixtures A core@1.2 registry-main verified, B ui@2.0 registry-mirror verified, C graph@3.1 registry-main unverified. Only registry-main is allowed. Require all three components in inventory.

## Build and check

1. Inventory A,B,C and count three entries.
2. Flag B for source and C for provenance, so block the release.
3. Replace B with allowed source and C with a verification-success fixture: permit release.
4. Delete C from evidence while leaving it in the release manifest: report a missing component and block.

## Hints

- Use structured verifier outputs and keep policy logic separate.

## Extra challenge

Attach findings to a standard build report with component identifiers.
