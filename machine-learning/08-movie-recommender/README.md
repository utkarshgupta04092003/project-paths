# 08. Movie Recommender

Build a recommender that predicts a viewer's ratings from people with similar taste. It helps a made-up film club pick what to watch next.

**Time:** about 18–24 hours

Before you start, you should know nested maps, sorting with tie rules, averages, and how to save data.

## What to build

- Store ratings as whole numbers from 1 to 5. Reject others. A new rating for the same viewer and movie replaces the old one.
- Compare two viewers only if they share at least two rated movies. `d` is their average absolute rating difference on shared movies. Similarity is `1 / (1 + d)`.
- Predict `viewer's mean + sum(similarity × (other's rating − other's mean)) / sum(similarity)`. Use every comparable viewer who rated the movie. Keep results from 1 to 5.
- With no such viewer, use the movie's mean. A viewer with no ratings also gets movie means. A movie absent from training uses the viewer's mean.
- Recommend unrated movies, highest prediction first, then lowest movie ID.
- Compare against a movie-mean baseline using MAE (average absolute miss) and RMSE (square root of the average squared miss).
- Keep test ratings out of every mean and similarity. Ratings survive a restart.

## Sample data

| Movie | Asha | Bo | Cyn | Dov |
| :--- | ---: | ---: | ---: | ---: |
| M1 Paper Moons | 5 | 5 | 4 | 2 |
| M2 Iron Orchard | 4 | 4 | 3 | 1 |
| M3 Quiet Tide | 2 | 2 | 3 | 5 |
| M4 Last Kite | 1 | 1 | 2 | 4 |
| M5 Glass Road | — | 5 | 2 | 1 |
| M6 Salt Harbor | — | 1 | 4 | 5 |

Asha's hidden test ratings are M5 = 4 and M6 = 2.

## Build and check

1. Load the table. Asha's similarities to Bo, Cyn and Dov are 1, 0.5 and 0.25.
2. Predict for Asha: M5 3.57, M6 2.43, in that order. The baseline gives M6 3.33 and M5 2.67. On the hidden ratings, your MAE and RMSE are 0.43; the baseline's are 1.33.
3. New viewer Eli gets M1, M6, M2, M3, M5, M4. New viewer Fay rates only M1 = 5 and gets M6 3.33, M2 3.00, M3 3.00, M5 2.67, M4 2.00. Restart and repeat.
4. Scale up with the public MovieLens 100K research set: train on `u1.base` and test on `u1.test`. Expect movie-mean RMSE between 0.99 and 1.07, and your RMSE to be lower. Report both.

## Hints

- Calculate means from training ratings only.
- Store similarities once per pair instead of recomputing them for every movie.
- Test the small table before the large file.

## Extra challenge

Try using only the 10, 30 or 80 most similar viewers. Choose using a validation set split from `u1.base`.
