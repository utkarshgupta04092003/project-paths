# 18. Feature Compression Study

Fit a one-dimensional representation of two related measurements.

**Time:** about 12–17 hours

Before you start, you should know centered vectors and a linear algebra library.

## What to build

- Center using training means.
- Order components by variance.
- Reconstruct from selected components.
- Compare with a mean-only baseline.
- Account for component sign ambiguity.

## Sample fixture

Training points (0,0),(2,2),(4,4). Validation point (4,2). Report error as squared Euclidean distance and use floating tolerance 0.000001.

## Build and check

1. Compute mean (2,2) and a first component parallel to (1,1).
2. Check one component retains all nonzero training variance and reconstructs all three training points.
3. Reconstruct validation point as (3,3) with squared error 2.
4. Use zero components to reconstruct validation at (2,2) with squared error 4.

## Hints

- Compare alignment via the absolute dot product with a normalized direction.

## Extra challenge

Repeat after feature scaling on differently scaled units.
