# 10. Thumbnail Processing Service

Build an API that makes small previews of images in the background. It helps a photo app show pictures quickly without loading the full files.

**Time:** about 8–12 hours

Before you start, you should know how to upload a file over HTTP, resize an image in code, and run a worker (a separate process that does background work).

## What to build

- `POST /images` takes a PNG file and a list of `widths`. Return `202` (accepted for later work) with an `id`. Return `400` if the file is missing, or the list does not have 1–5 different whole numbers from 1 to 2000. The worker, not the upload, checks the image content.
- `GET /images/{id}` returns `200` with `status` (`queued`, `processing`, `done`, or `failed`), `error`, and `sizes`. Each size has `requestedWidth`, `status` (`pending`, `ready`, or `failed`), `width`, and `height`. The last two are `null` until ready.
- `GET /images/{id}/previews/{requestedWidth}` returns `200` with the PNG when ready, or `409` while pending. Return `404` for an unknown ID, a width not requested, or a failed size.
- Keep the shape. New height is source height × new width ÷ source width, rounded to the nearest whole number. Halves round up. Never enlarge: if the requested width exceeds the source width, keep the source size.
- A broken image makes the job and all its sizes `failed`, with a clear `error`. The worker then moves on.
- Keep jobs and files after a restart. A job that was processing when the worker stopped must run again, with one preview per requested width.

## Sample images

Make these in any paint program, or with a short script. Set the exact pixel size, draw a circle so stretching is easy to see, and save as PNG.

| File | Width | Height |
| :--- | ---: | ---: |
| `sample.png` | 1200 | 800 |
| `tall.png` | 500 | 750 |
| `half.png` | 400 | 125 |
| `small.png` | 200 | 100 |

For `broken.png`, save the words `not an image` in a text file with that name.

## Build and check

Use widths 120 and 300 for every upload.

1. Accept work. With the worker stopped, upload `sample.png`. Get `202`. The job is `queued`, both sizes are `pending`, and the 120 preview returns `409`. Try no file, width 0, and widths 120 and 120. Each returns `400`.
2. Make previews. Start the worker. The job becomes `done`, with previews of 120 × 80 and 300 × 200. Open the downloaded files to confirm their pixel sizes. Asking for the 500 preview returns `404`.
3. Check the sizing rules. `tall.png` gives 120 × 180 and 300 × 450. `half.png` gives 120 × 38 and 300 × 94. `small.png` gives 120 × 60, and requested width 300 gives 200 × 100.
4. Recover. Upload `broken.png`, then `sample.png`. The first is `failed` and its previews return `404`. The second becomes `done`. Stop the worker, upload again, restart the API and worker, and check that the job finishes with two previews.

## Hints

- Save each job before you reply to the upload.
- Think about what the worker finds if it stopped halfway through writing a file.

## Extra challenge

Offer a preview that fits inside a square without stretching or cutting the image.
