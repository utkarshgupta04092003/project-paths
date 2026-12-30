# 32. Personal Portfolio Builder

Build a tool where a person edits a small portfolio site, previews it, and publishes it. It helps them improve their pages without breaking what visitors see.

**Time:** about 18–24 hours

Before you start, you should know how to save ordered records, check who owns them, and serve both public and signed-in pages.

## What to build

- The site has an About page and a Projects page. The owner can add, edit, move, and delete sections. Each section needs a heading and text. Text is shown exactly as typed, never run as page code.
- Changes are saved to one **draft**. A preview shows the draft only to its owner.
- A save from an out-of-date draft (someone saved after you loaded it) is rejected with a request to reload.
- **Publish** copies both pages into a numbered version (v1, v2, and so on) and makes it live. Publishing a draft that matches the live version is rejected.
- Anyone can view the live version without signing in. Before the first publish, visitors see "Nothing published yet".
- **Restore** copies an older version into a new live version. It does not change the draft or any older version.
- The server lets only the owner read or change the draft and versions. Everything stays after a reload or restart.

Use test accounts Nora (owner) and Ravi (another user).

## Sample content

| Page | Heading | Text |
| :--- | :--- | :--- |
| About | Hello | I am Nora Vale and I make small tools. |
| Projects | Tide Clock | A clock that shows made-up tide times. |
| Projects | Seed Sorter | A list that sorts a pretend seed box. |

## Build and check

Use separate browser sessions (windows with separate sign-ins).

1. As Nora, enter the content and preview it. A signed-out window shows "Nothing published yet". From Ravi's session, send a request straight to the server (skipping the page) to read Nora's draft. It is rejected.
2. Publish v1. The signed-out window shows both pages, with Tide Clock first. Change the About text to "I build small tools for pretend clubs." and move Seed Sorter to the top. Save. The public site still shows v1. Publish v2 and see both changes. Publishing again is rejected.
3. Open the draft in two sessions as Nora. In the first, rename "Hello" to "Welcome" and save. In the second, without reloading, change the Tide Clock text and save. It is rejected. From Ravi's session, send a publish request for Nora's site. v2 stays live.
4. Restore v1. It becomes live as v3: the heading is "Hello", the About text is the original, and Tide Clock is first. The preview still shows "Welcome", the new About text, and Seed Sorter first. Restart the server. Versions v1 to v3 remain. Publish the draft as v4, and visitors see "Welcome". Finally, save `<b>Bye</b>` as the About text. The preview shows those characters, not bold text.

## Hints

- The draft changes. A published version should never change.
- How can the server tell which draft a save started from?

## Extra challenge

Show which sections were added, removed, or changed between two versions.
