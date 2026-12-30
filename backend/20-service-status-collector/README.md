# 20. Service Status Collector

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Gather sample service results and report outages without duplicate alerts.

## Sample setup

Use simulated status checks for a search service and a jobs service.

## Build and check

1. Record results over three rounds and expose the latest state of each service.
2. Make jobs fail in two rounds. Show one ongoing outage and update it when checks recover.
3. Make a status check take too long. Count it as unknown or failed using a documented rule.

## Hints

- Track state changes separately from individual check results.

## Extra challenge

Show a timeline with time spent in each state.
