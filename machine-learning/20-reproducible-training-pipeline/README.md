# 20. Reproducible Training Pipeline

Build a training pipeline (a chain of steps from raw data to a scored model) that records where every result came from and reruns only what changed. It helps a made-up delivery team prove how a model was made.

**Time:** about 12–16 hours

Before you start, you should know file reading and writing, simple line fitting, and what a hash is (a short fingerprint of some content; use SHA-256).

## What to build

- Four steps: `clean`, `split`, `fit`, `evaluate`.
- Clean: drop rows with a blank value, keep only the first row of a repeated ID, sort by ID, and write a fixed format.
- Split: IDs divisible by 4 go to a validation file, others to a training file.
- Fit: multiply `x` by a configured `scale` (above 0), then find `w` in `y = w × scaled x` with `w = sum(x × y) / sum(x × x)`. Save `w` and `scale` together.
- Evaluate: MAE (average absolute miss), beside a baseline that predicts the mean training `y`.
- Each step's key is a hash of its name, its code version, its settings and its input files. If the key was seen before, reuse the saved output. Step outputs contain no times or paths.
- Fit shuffles training rows using a configured seed (a number that fixes random order).
- A manifest (record of the run) lists keys, file hashes, settings, seed, language and library versions, and run time.
- Prediction applies the saved `scale`. Refuse if the current setting differs, or if the model file no longer matches its recorded hash.

## Sample data

CSV with columns `id,x,y`, scale 1, seed 7:

`1,1,3 · 2,2,5 · 3,3,10 · 4,4,12 · 5,5,15 · 6,6,17 · 7,7,22 · 8,8,24 · 9,9,26 · 10,10,31 · 11,,9 · 12,12,36 · 13,13,39 · 5,50,1`

Each group between dots is one row.

## Build and check

1. Run. All four steps execute. Clean keeps 12 rows: 9 training, 3 validation. `w` is 3.0063, MAE 0.0506, baseline MAE 9.78. Predicting `x = 20` gives 60.13.
2. Run again: all four are reused. In an empty directory, all four execute again, with equal outputs, and manifests equal except run time and paths. Seed 8 must give `w` within 0.000000001.
3. Keep the first run's saved outputs. Append the row `14,,9`: only `clean` executes, because its output is identical. Restore the file and set scale 2: `fit` and `evaluate` execute, `w` is 1.5032, MAE is unchanged.
4. Restore scale 1. Change row 4's `y` to 13: `clean`, `split` and `evaluate` execute, `fit` is reused, and MAE is 0.3671. Restore the file. Ask the scale-1 model to predict with current setting 2: refused. Edit `w` by hand in the saved model: loading is refused.

## Hints

- Hash contents, never file dates.
- Write numbers and lines in one fixed way.
- Print why each step ran or was reused.

## Extra challenge

Add a command that takes a prediction and lists every file and setting behind it.
