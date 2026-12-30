# 20. Reproducible Training Pipeline

Recreate a small model from a clean directory and track where it came from.

**Time:** about 14–20 hours

Before you start, you should know model fitting and file formats.

## What to build

- Version dataset, split, feature config and output manifest.
- Include seeds and dependencies.
- Use the same feature transform offline and at inference.
- Report mismatch if input lineage differs.

## Sample fixture

Training fixture A=(1,2), B=(2,4); validation C=(3,6). Fit a through-origin line y=wx. Set feature config scale x by 1; alternate scale by 2.

## Build and check

1. Train on A and B and confirm weight 2 and prediction 6 for C.
2. Rebuild in a clean directory with the same numerical settings and verify equal manifest contents excluding run time and equal predictions.
3. Apply alternate config: weight 1 and prediction 6 when both paths scale x by 2.
4. Simulate a mismatched serving config with weight 1 and scale 1: flag incompatible configuration before serving; an unguarded prediction would be 3.

## Hints

- Persist feature parameters with the artifact and validate their version at load time.

## Extra challenge

Run the reproducibility check in an automated local build.
