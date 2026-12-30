# 10. Thumbnail Processing Service

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Resize images in a queue and report which sizes are ready.

## Sample setup

Use one 1200 by 800 sample image and request widths of 120 and 300 pixels.

## Build and check

1. Accept the image and return a job ID. Have the worker create both previews.
2. Check that each preview keeps the same shape and becomes available when ready.
3. Send a broken image and confirm that the job fails clearly while later jobs still complete.

## Hints

- Store the source and output size with each job.

## Extra challenge

Let clients request a preview that fits a square without stretching it.
