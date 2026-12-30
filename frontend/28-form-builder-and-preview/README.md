# 28. Form Builder and Preview

Build a tool that helps an event organizer design a signup form and try it before sharing it.

**Time:** about 12–16 hours

Before you start, you should know how to create form controls from data, check input, manage focus (where key presses go), and save data in the browser.

## What to build

- Let users add, rename, delete, and move fields up or down. Types are Text, Email, and Choice (pick one option). Each field can be required. New fields go last.
- Labels use 1 to 40 characters and are unique ignoring case. A Choice needs at least two options, each non-blank and unique ignoring case. Reject invalid edits and keep the old field.
- Show a live preview in the same order. Any change to the form clears preview answers and messages.
- On Submit, ignore outer spaces. A blank required field says “[label] is required”. A filled Email field must have one `@`, text before it, a domain with a dot between other characters, and no spaces. Otherwise say “[label] must be an email address”.
- Show messages beside fields and focus the first bad one. A valid submit lists labels and answers on the page. Send nothing.
- Save the form, but not test answers. With no fields, show “No fields yet” and disable Submit.
- Support keyboard use. After a move, keep focus on the move button; if it becomes disabled, use the field's other move button. At 360 pixels wide, avoid sideways scrolling.

## Sample form

Load this on the first visit only.

| Label | Type | Required | Options |
| :--- | ---: | ---: | ---: |
| Name | Text | Yes | |
| Email | Email | No | |
| Attending | Choice | Yes | Yes, No |

## Build and check

1. Preview Name, Email, Attending. Submit blank. Only Name and Attending should show required messages, and Name should have focus.
2. Require Email and submit blank. Expect three messages. Enter Name `Ravi`, Email `ravi@example`, and choose Yes. Only Email should fail, with the email message. Change it to `ravi@example.com` and check for all three answers.
3. Rename Email to `Contact email`. Using the keyboard, move Attending up twice. Builder and preview should read Attending, Name, Contact email. Submit blank and check messages in that order. Try renaming Name to `contact email`, adding option `yes`, and removing option No. All should be rejected.
4. Add an optional Text field, City. Reload and check for Attending, Name, Contact email, City, with only City optional. Delete every field and reload. Check for “No fields yet” and a disabled Submit. View at 360 pixels wide.

## Hints

- Give each field a permanent ID so renaming or moving keeps its settings.
- Build the editor and preview from the same list.
- Keep checking rules apart from the code that shows messages.

## Extra challenge

Show a field only when an earlier Choice field has a particular answer.
