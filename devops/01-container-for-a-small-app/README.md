# 01. Container for a Small App

Package a tiny web app into a container (a sealed box holding a program and what it needs). It helps a teammate run your app without installing its tools.

**Time:** about 4–7 hours

Before you start, you should know how to write a small web server, run commands in a terminal, and read and write a text file.

## What to build

- The app listens on port 8000 and offers the endpoints below. It saves the visit count in a file in a data folder. A missing file means 0.
- Write a build file that makes an image (the saved package a container starts from). Name an exact base image version, not "latest".
- Inside the container, run the app as a user that is not the administrator (user ID is not 0).
- Keep the data folder in a volume (storage that outlives the container).
- List files that must stay out of the image in an ignore file.
- The app stops within 5 seconds when asked to stop.
- Visits sent at the same moment are all counted.

## Sample app

| Request | Result |
| :--- | ---: |
| `GET /health` | 200, `ok` |
| `GET /greet?name=Asha` | 200, `Hello, Asha` |
| `GET /greet` or an empty name | 200, `Hello, guest` |
| `POST /visits` | 201, `{"count": n}` after adding 1 |
| `GET /visits` | 200, `{"count": n}` |
| `GET /version` | 200, `{"version": "..."}` |
| Any other path | 404 |

The version comes from the `APP_VERSION` setting, or `dev` if it is not set.

In your project folder, also create `secret-notes.txt` containing `do-not-ship`.

## Build and check

1. Run the app without a container, with an empty data folder. The count is 0. Three posts return 1, 2 and 3. `/greet?name=Asha` says `Hello, Asha`, `/greet` says `Hello, guest`, `/nope` returns 404, and `/version` shows `dev`.
2. Build the image and tag it `1.0.0`. Start a container with a new volume, `APP_VERSION=1.0.0`, and your computer's port 8080 connected to port 8000. `/health` says `ok`, the version is `1.0.0`, and the count is 0. Post twice and read 2.
3. Stop and remove the container, but keep the volume. Start a new one the same way. The count is 2, and one post returns 3. Start a second container on port 8081 with no volume of yours. Its count is 0. Remove it.
4. Look inside the running container. The app's user ID is not 0, and `secret-notes.txt` is nowhere in it. Send 20 posts at once to port 8080, then read 23. Stop it and time it: under 5 seconds. Start a new container with the same volume and `APP_VERSION=1.0.1`. The version is `1.0.1` and the count is still 23.

## Hints

- An app that listens only on `localhost` inside a container cannot be reached from outside it.
- Check who owns the data folder before you switch users.
- Find out which process receives the stop signal (the message asking a program to end).

## Extra challenge

Build the image in two stages so build-only tools are left out. Compare the two image sizes.
