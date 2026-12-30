# 46. Cross-Service Trace Viewer API

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Group logs for the same request across several sample services.

## Sample setup

Use one demo request that crosses an entrance service, an order service, and a storage service.

## Build and check

1. Collect one trace record from each service and show them under the same request ID.
2. Run two requests together and check that their records stay in separate traces.
3. Remove a storage record from one trace. Show it as incomplete rather than filling the gap with another request.

## Hints

- Pass a common request ID between services and keep a separate ID for each step.

## Extra challenge

Compare the slowest step across many sample traces.
