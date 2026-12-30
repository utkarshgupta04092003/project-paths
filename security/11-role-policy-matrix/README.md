# 11. Role Policy Matrix

Build a command that reviews who may do what in a small publishing team, before those rules go live. It helps a reviewer spot people with more power than their job needs (least privilege).

**Time:** about 6–9 hours

Before you start, you should know sets, walking through linked items and reading a structured file such as JSON.

This is an offline review of a made-up policy file.

## What to build

- A permission is `resource:action`. A role lists its own grants, a ceiling (the most it may ever hold) and roles it includes. Its effective permissions are its own plus everything included, at any depth.
- Role findings: `unknown-permission` (not in the known list, and otherwise ignored), `duplicate-grant` (listed twice in one role's own grants), `missing-reason` (a sensitive own grant with a blank reason) and `excess` (an effective permission above the ceiling).
- Separation of duties (one person must not hold both of two powers): report `conflict` if a role or user holds both `article:edit` and `article:publish`, or both `billing:edit` and `user:edit`.
- A user holds the permissions of all their roles. A missing role gives `unknown-role` and adds nothing.
- `check` prints `kind name code item`, roles before users, sorted by name, code, then item. Exit (the number a command returns) with 0 for no findings, 1 for findings, and 2 for a role that includes itself through any chain.
- `diff old new` prints `user + permission` or `user - permission`, sorted by user, then permission.

## Sample policy

Known permissions: `article:view`, `article:edit`, `article:publish`, `article:delete`, `comment:view`, `comment:delete`, `billing:view`, `billing:edit`, `user:view`, `user:edit`.

Sensitive: `article:publish`, `article:delete`, `comment:delete`, `billing:edit`, `user:edit`. A reason is shown in brackets. Below, R means `article:view, comment:view`.

| Role | Includes | Own grants | Ceiling |
| :--- | ---: | ---: | ---: |
| reader | none | R | R |
| writer | reader | article:edit | R, article:edit |
| publisher | reader | article:publish (release duty) | R, article:publish |
| chief | writer, publisher | none | R, article:edit, article:publish |
| moderator | reader | comment:delete (blank), comment:view | R, comment:delete |
| billing | none | billing:view, billing:edit (invoices), billing:view | billing:view, billing:edit |
| useradmin | none | user:view, user:edit (onboarding) | user:view, user:edit |
| support | reader, billing | user:view | R, billing:view, user:view |
| intern | reader | article:export | R |

Users: asha (writer); ben (writer, publisher); chen (publisher, moderator); dara (billing); eli (billing, useradmin); fay (reader, guest).

## Build and check

1. Print effective permissions. chief has 4, support has 5 (including `billing:edit`), moderator has 3 and intern has 2.
2. Add role checks. There are exactly five findings, in this order: billing `duplicate-grant billing:view`; chief `conflict article:edit+article:publish`; intern `unknown-permission article:export`; moderator `missing-reason comment:delete`; support `excess billing:edit`. Exit 1.
3. Add user checks. Three more lines follow: ben `conflict article:edit+article:publish`, eli `conflict billing:edit+user:edit`, fay `unknown-role guest`.
4. Make a fixed copy: remove the repeated and unknown grants; give moderator a reason; make chief include only writer and support only reader; give ben only writer, eli only billing and fay only reader. `check` exits 0. `diff` from the sample to the copy prints three lines: ben loses `article:publish`; eli loses `user:edit` and `user:view`. Now make reader include chief: exit 2.

## Hints

- Remember which roles you have visited on the current path.
- A blank reason and a permission above the ceiling are separate questions.

## Extra challenge

For every finding about an effective permission, print the chain of roles that grants it.
