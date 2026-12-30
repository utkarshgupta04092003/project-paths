# 40. Multi-User Course Builder

Build a tool where writers edit lessons and a reviewer approves the course before readers see it. It helps a teaching team change lessons without publishing unchecked text.

**Time:** about 24–34 hours

Before you start, you should know how to keep copies of related records, check roles on the server, and detect edits made from old data.

## What to build

- Writers share a draft of each lesson's title and text. Blank values are rejected. A save from an out-of-date lesson draft (changed since it was loaded) is rejected.
- A writer submits all lessons as a numbered course version: v1, v2, and so on. It is **In review** and never changes, even when drafts do.
- Only one version can be In review. A draft matching the latest submitted version cannot be submitted again.
- The reviewer either **Approves** it or marks it **Changes requested** with a comment.
- A writer can publish only an Approved version numbered higher than the published one.
- Signed-out readers see only the published version, or "Not published".
- The server enforces roles and states, even for simultaneous requests. Drafts, versions, and decisions stay after a reload or restart.

Use test accounts Wen and Max (writers) and Rhea (reviewer).

## Sample course: Bike Care

| Lesson | Title | Text |
| :--- | :--- | :--- |
| L1 | Check the brakes | Squeeze each lever. The wheel should stop. |
| L2 | Oil the chain | Put one drop on each link. |

## Build and check

Use separate browser sessions (windows with separate sign-ins).

1. Wen enters both lessons and submits v1. Max adds "Wipe off the rest." to L2's draft. v1 still has the old text. From Wen's session, send a request straight to the server (skipping the page) to approve v1. It is rejected. Publishing v1 also fails.
2. Rhea's change request with no comment is rejected. She sends "Say what to do if the wheel keeps turning." Wen adds "If not, ask for help." to L1 and submits v2. Rhea approves it, and Wen publishes it. A signed-out reader sees both added sentences.
3. Open L1 in Max's and Wen's sessions. Max changes its title to "Test the brakes" and saves. Wen, without reloading, edits the text and saves. It is rejected. Readers still see "Check the brakes". Max submits v3. Submitting again or publishing v3 is rejected.
4. From Rhea's session, send a draft edit straight to the server. It is rejected. Rhea approves v3, and Wen publishes it. Readers see "Test the brakes". A request to publish v2 again is rejected. Restart the server: v1 is Changes requested with its comment, v2 and v3 are Approved, and v3 is published.

## Hints

- Approval belongs to one exact copy, not to "the course".
- Give each lesson draft a number that grows with every save.

## Extra challenge

Show reviewers which lesson text changed since the last Approved version.
