# 38. Workshop Media Review

Build a site where a maker uploads a short video and invited reviewers comment on exact moments. It helps them discuss changes without losing track of which clip they mean.

**Time:** about 24–32 hours

Before you start, you should know how to upload and store files, control a video player from code, and limit access to invited users.

## What to build

- The owner uploads an MP4 or WebM video, up to 50 MB and 60 seconds, then invites reviewers. The server checks that the file is really a video, not just its name.
- Only the owner and invited reviewers can see the video, its file address, and comments.
- A comment has non-blank text and a whole second from 0 to the clip length. Comments are listed by time, then posting order. Choosing one jumps the player there.
- Invited people and the owner can reply to or resolve (mark finished) a comment. Show who resolved it. A resolved comment accepts no replies.
- Only the owner can upload a new version. Each comment stays with its original version, and old versions remain playable.
- Videos, comments, and replies stay after a reload or restart.

Use test accounts Ida (owner), Jun and Kit (reviewers), and Lou (not invited).

## Sample media

With a phone or screen recorder, make two clips of a running stopwatch: version 1 lasts 30 seconds and version 2 lasts 20 seconds. Also rename a small text file to `fake.mp4`.

| Order posted | Author | Second | Comment on version 1 |
| :--- | ---: | ---: | ---: |
| First | Jun | 12 | Title is hard to read |
| Second | Kit | 5 | Louder please |
| Third | Kit | 12 | Crop the edge |

## Build and check

Use separate browser sessions (windows with separate sign-ins).

1. Ida's upload of `fake.mp4` is rejected. She uploads version 1 and invites Jun and Kit. Add the comments. The list reads: Louder please, Title is hard to read, Crop the edge. Choosing the second moves the player to 0:12. A comment at second 31 is rejected.
2. Kit replies "Use a bigger font" to the title comment and resolves it. Jun reloads and sees both; his reply is rejected. From Lou's session, send requests straight to the server (skipping the page) for the comments and the video file. Both are rejected.
3. Ida uploads version 2. It has no comments, while version 1 has all three. From Jun's session, send a new-version upload straight to the server. It is rejected. A comment at second 25 on version 2 is rejected.
4. At the same moment, Jun and Kit each add a comment at second 3 on version 2. Both are saved. Restart the server. Both clips play, version 1 keeps three comments and one reply, and version 2 has two comments.

## Hints

- Link a comment to one video version, not just to the project.
- Protecting the page does not automatically protect the file.

## Extra challenge

Let reviewers comment on a time range and replay just that part.
