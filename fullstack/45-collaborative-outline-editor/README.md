# 45. Collaborative Outline Editor

Build an outline that several people can edit together, with a history of who changed what. It helps a study team write without silently losing work.

**Time:** about 36–50 hours

Before you start, you should know how to push live updates to open pages, store drafts in the browser, and check user roles on a server.

## What to build

- An outline has titled sections with text. The owner and editors can change a section and press **Save**. Viewers can only read. Titles cannot be blank, but text can.
- Each section has a **revision** number, starting at 1. A save that changes it raises the number by 1. An unchanged save does nothing.
- Connected users see saved changes within 2 seconds. An incoming change never overwrites unsaved typing.
- A draft remembers the revision it started from. If that is now old, Save shows a **conflict** with both versions. The user can keep the current one (discarding the draft) or save their own or a combined version.
- Changes to different sections do not conflict.
- Disconnected edits are marked **Unsaved**, kept in the browser, and sent on reconnect under the same conflict rule. Add a test Disconnect and Reconnect button.
- Each section lists every revision's text and author. Saved work survives a server restart. The server enforces permissions and revisions.

Use test accounts for Ines (owner), Theo (editor), and Kim (viewer).

## Sample outline

All sections start at revision 1, written by Ines.

| Section | Text |
| :--- | :--- |
| Introduction | We study how shade affects seedlings. |
| Methods | Grow ten bean plants. |
| Notes | Ask about soil. |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Ines changes "seedlings" to "bean seedlings" in Introduction and saves. Theo changes Notes to "Buy soil on Friday." and saves. Both screens show both changes, at revision 2, with the right authors.
2. Both start editing Methods. Ines types "Grow twelve bean plants." Theo types "Grow ten bean plants for two weeks." Ines saves first. Theo's typing stays. His Save shows a conflict. He saves "Grow twelve bean plants for two weeks." Methods is revision 3, and its authors are Ines, Ines, Theo.
3. Theo disconnects and changes Notes to "Buy soil on Monday." Ines adds "indoors" to Introduction. On reconnect, Notes and Introduction are both revision 3. Theo disconnects again and drafts "Buy pots." in Notes. Ines saves "Soil is bought." Theo reconnects, sees a conflict, and keeps the current text. Notes is revision 4.
4. From Kim's session, send a save straight to the server (skipping the page). It is rejected. Send two different Methods saves from Ines and Theo at once, both based on revision 3. One succeeds, and the other gets a conflict. Restart: Methods is revision 4.

## Hints

- Keep the text someone is typing apart from the last saved text.
- Make the revision check and the save happen as one action.

## Extra challenge

Let an editor restore one section's old text as a new revision.
