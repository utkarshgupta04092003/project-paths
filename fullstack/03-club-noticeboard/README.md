# 03. Club Noticeboard

Build a noticeboard where club members can read notices and editors can manage them.

**Time:** about 10–14 hours

Before you start, you should know how to build a form, save records on a server, and use your framework's sign-in features.

## What to build

- Create two demo roles. Members can read notices. Editors can also create, edit, and remove notices.
- Ask people to sign in before showing notices. Give each notice a title, body, and date. Show newest notices first.
- Show edit controls only to editors. Check the signed-in user's role on the server every time a notice is created, changed, or removed.
- Keep notices on the server after a reload or restart. Provide a sign-out button and clear feedback when an operation fails.
- Use an established sign-in library or service. Set demo roles on the server so a user cannot choose their own role from the sign-in form.

## Sample accounts and notices

Use one editor named Asha and one member named Ishan. Create a notice named “Saturday cleanup” with the text “Meet at the east gate at 9 a.m.”

## Build and check

1. Open the noticeboard while signed out. Check that it asks you to sign in. Sign in as Asha and post Saturday cleanup.
2. Sign in as Ishan in another browser session. Check that the notice appears. Add an automated permission check that verifies a member's update request returns HTTP 403 and leaves the notice unchanged.
3. Sign in as Asha and change the meeting time to 10 a.m. Reload Ishan's page and check that it shows the new time. Restart the server and check again.
4. Sign out as Ishan and return to the board. Check that it asks for sign-in again.

## Hints

- Make a small table of what each role can do before building the screens.
- Share one server-side role check across the operations that edit notices.

## Extra challenge

Add drafts. Let editors see them before publishing while members see published notices only.
