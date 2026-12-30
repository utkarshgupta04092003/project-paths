# 50. Multi-Tenant Community Portal

Build one portal that serves several separate communities (called **tenants**). It helps each group manage its own posts, settings, and people without exposing them to others.

**Time:** about 40–55 hours

Before you start, you should know how to model users with several memberships, check access on a server, and detect edits made from outdated data.

## What to build

- Each community has its own posts, settings, and members. A person can have a different role in each: **Editor** or **Member**.
- Members read their community's posts. Editors also add and edit posts, change settings, and remove other people from that community.
- Settings are theme (Light or Dark), contact email, and invite code. Only that community's editors can read the email and code.
- Post titles and bodies cannot be blank. Titles are unique within one community, but may repeat in another.
- Changing a web address or record ID never crosses communities. Non-members get the same "not found" result as for a missing community.
- A removed person loses access on their next request.
- A settings save based on an old copy is rejected. All rules are enforced by the server, and data survives a restart.

Create test data with a setup script; no sign-up page is needed.

## Sample data

Each community has one editor displayed as **Alex**, using a different sign-in, and one post titled **Welcome**. Mo is a Member of Oak and an Editor of Pine.

| Community | Theme | Contact email | Invite code | Welcome body |
| :--- | ---: | ---: | ---: | ---: |
| Oak | Light | oak@example.test | OAK-111 | Hello from Oak. |
| Pine | Light | pine@example.test | PINE-222 | Hello from Pine. |
| Cedar | Light | cedar@example.test | CEDAR-333 | Hello from Cedar. |

## Build and check

Use separate browser sessions (windows with separate sign-ins).

1. Each Alex sees only their own Welcome. Oak Alex cannot add another Welcome, but adds "Picnic" with body "Saturday." Oak has two posts; Pine and Cedar have one.
2. Oak Alex changes the theme to Dark. Restart the server. Oak is Dark, while Pine and Cedar stay Light.
3. From Pine Alex's session, send requests straight to the server (skipping the page) to read Oak's settings, edit its Welcome, and read Picnic by its ID through Pine's address. All return "not found", without Oak's content.
4. Mo reads Oak, but Mo's direct settings change there is refused. Mo opens Pine's Welcome for editing. Pine Alex removes Mo from Pine. Mo's save is refused, but Oak still works. Cedar Alex opens settings in two windows, saves Dark in one, then changes the invite code in the other. The second save is rejected: Cedar is Dark with code CEDAR-333.

## Hints

- A signed-in user is not automatically a member of the requested community.
- Check which community every looked-up record belongs to.

## Extra challenge

Let a central administrator see post and member counts, but no posts or private settings.
