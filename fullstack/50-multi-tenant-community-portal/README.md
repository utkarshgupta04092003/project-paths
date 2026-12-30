# 50. Multi-Tenant Community Portal

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Give each group its own settings, roles, and saved records.

## Sample setup

Use three demo communities with the same display names for one editor and one post.

## Build and check

1. Let each editor manage only their own community's posts and settings.
2. Change the theme in one community. Confirm that the other two keep their values.
3. Check that a user cannot read another community's private settings through the app's regular interfaces.

## Hints

- Carry a community ID through queries and permission checks.

## Extra challenge

Let a central admin see community usage totals without seeing private content.
