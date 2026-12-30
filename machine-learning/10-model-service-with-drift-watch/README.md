# 10. Model Service with Drift Watch

Build a web service that trains a model, serves predictions, and warns when incoming data changes. It helps a made-up courier decide whether a parcel needs a bike or a van.

**Time:** about 30–40 hours

Before you start, you should know how to build a JSON web service, store data safely, and write automated tests.

## What to build

- Load a fixed test set at startup; never train on it. `POST /models` takes rows of `weight,size,label` (`bike` or `van`), averages each class, and returns `201` with `version` (1, 2, …), `status: candidate` and `testScore`. Missing classes or non-positive values give `400`.
- Prediction picks the nearer class average by squared distance; ties give `bike`.
- `POST /models/{version}/promote` returns `200` and makes it active. Return `409` if its test score is lower than the active model's, or `404` if unknown.
- `POST /predict` takes `weight` and `size`; returns `200` with `id`, `label`, `version`. Invalid input gives `400`; no active model gives `503`.
- `POST /labels` takes `id` and true `label`: `200` when saved or repeated, `409` if changed, `404` if unknown, `400` if invalid.
- `GET /status` returns `200` with `activeVersion`, `count`, `psi`, `drift`, `labelled` and `accuracy`, using the latest 8 predictions. Accuracy covers labelled ones, or is null.
- Drift status is `collecting` below 8 (`psi` null), `alert` when PSI > 0.2, otherwise `ok`.
- Promotion clears the window. Everything survives restart, and simultaneous predictions get different IDs.

PSI compares weight spread in three bins: ≤2.5, above 2.5 to 8.5, and above 8.5. Each bin share is `(count + 1) / (rows + 3)`. Sum `(recent − training) × ln(recent / training)`, using the active model's training rows.

## Sample data

Each entry is `(weight,size)`.

Training bikes: (1,2), (2,3), (3,2), (2,1). Vans: (8,9), (9,8), (10,9), (9,10).

Test: bike (2,2), (3,3), (4,5); van (8,8), (10,10), (6,7).

Added later: four rows of (12,3), labelled bike (a new cargo bike).

## Build and check

1. Before training, predicting gives `503`. Train: version 1, test score 6/6. Promote it. Baseline (always bike) scores 3/6.
2. Predict the eight training parcels and label them correctly: PSI 0.000, `ok`, accuracy 1.000. Weight -1 gives `400` and count stays 8. Label an unknown ID: `404`. Relabel a bike as van: `409`.
3. Send eight (12,3) parcels: all `van`; PSI 0.946, `alert`. Label them bike: accuracy 0.000. Restart and check again.
4. Train the original eight plus four new rows: version 2, score 6/6. Promote: `collecting`. Repeat the eight parcels: `bike`; labels give accuracy 1.000, but PSI 0.397 still alerts. Train the original rows with swapped labels: version 3 scores 0/6 and promotion gives `409`. Promote version 1: (12,3) gives `van` again.

## Hints

- Make promotion one all-or-nothing change.
- Drift means inputs changed, not that answers are wrong.

## Extra challenge

Run a candidate silently beside the active model and report where they disagree.
