# 49. Traffic Replay Test Harness

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Replay saved sample requests against two versions and compare behavior.

## Sample setup

Create a set of synthetic create, list, and edit requests for a sample task API.

## Build and check

1. Replay the requests in order against two local versions with the same starting data.
2. Change an expected field in one version and show which request produced the difference.
3. Ignore only values that you clearly mark as variable, such as test timestamps. Compare the rest.

## Hints

- Reset sample data before each replay so earlier runs do not affect later ones.

## Extra challenge

Compare response times as well as response content.
