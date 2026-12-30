# 47. Shared Design Review Workspace

Build a workspace where people comment on exact spots in a design and compare versions. It helps a designer see which feedback belongs to which picture.

**Time:** about 35–48 hours

Before you start, you should know how to upload and protect files, place page elements over an image, and check access on a server.

## What to build

- An owner creates a project, uploads PNG images as numbered versions, and invites reviewers. Old versions are never replaced. Other files are rejected.
- The owner and reviewers can click an image to add a comment with a **pin** (a marker). Save its version and position as percentages of image width and height. Blank comments are rejected.
- Pins stay on the same spot when the image changes size.
- A side-by-side view compares two versions. Each image shows only its own open pins.
- When one version is shown, comments from others appear in a list labelled by version, never as pins on this image.
- The owner or comment's author can mark it **Resolved**. Its pin hides, but the comment remains listed.
- The server limits images and comments to project members. Simultaneous uploads get different version numbers. Data survives a restart.

Use test accounts for Lina (owner), Marco (reviewer), and Zed (not invited).

## Sample images

Make two 800 × 1000 pixel PNG files with white backgrounds. Both have a red 200 × 200 square with its top-left corner at (300, 400). Each has a blue 600 × 120 heading block, containing "BOOK FAIR", at the position below.

| File | Heading top-left | Heading center |
| :--- | ---: | ---: |
| poster-v1.png | (100, 80) | (400, 140) |
| poster-v2.png | (100, 780) | (400, 840) |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Lina's upload of a text file is rejected. She uploads version 1 and invites Marco. Marco clicks the heading center and writes "Increase the contrast." The pin is stored at 50%, 14% (allow 1 percentage point for clicking). A blank comment is rejected.
2. Lina uploads version 2. Compare them: the pin appears only on version 1. Display version 1 at 400 × 500, then 200 × 250. The pin is near (200, 70), then (100, 35), measured inside the image.
3. Open version 2 alone. It has no pins, but lists Marco's comment under Version 1. Marco pins "Leave more space below." on the new heading, near 50%, 84%. Lina resolves the first comment. Restart and check both.
4. From Zed's session, request version 2's image and comments straight from the server (skipping the page). Both are refused. Marco's direct upload is refused. In two sessions as Lina, upload an image in each at once. Both are saved, as versions 3 and 4.

## Hints

- Screen pixels change with size. What measurement does not?
- An image's web address also needs an access rule.

## Extra challenge

Let a reviewer copy an open comment to a chosen spot on a newer version, keeping a link to the original.
