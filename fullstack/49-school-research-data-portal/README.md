# 49. School Research Data Portal

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Let teams upload sample datasets, label them, and request access.

## Sample setup

Use two fictional research teams and three synthetic datasets. Mark one dataset Restricted.

## Build and check

1. Upload the datasets and describe their columns and versions.
2. Have the second team request access to Restricted. An owner can approve it, and the app should record the decision.
3. Check through normal app operations that an unapproved account cannot download the restricted data.

## Hints

- Keep dataset metadata and access decisions in separate records.

## Extra challenge

Expire access and make owners confirm renewals.
