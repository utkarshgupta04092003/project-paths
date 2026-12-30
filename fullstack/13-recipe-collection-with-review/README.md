# 13. Recipe Collection With Review

Build a recipe site where contributors write recipes and an editor checks them before readers see them. It helps a community share recipes without publishing half-finished ones.

**Time:** about 18–24 hours

Before you start, you should know how to save records with lists inside them, check ownership and roles on the server, and keep two versions of the same record.

## What to build

- A contributor can save a draft with a title, ingredients, and numbered steps. Submitting needs a title, at least one ingredient, and at least one step, none blank.
- A submitted draft is **In review** and cannot be edited. The editor can publish it or choose **Changes requested**, with a required comment. An empty review list says so.
- Anyone, even signed out, can read published recipes. They never see drafts or comments.
- Editing a published recipe makes a new draft. The old published text stays public until the editor publishes the update.
- The server lets contributors read and change only their own drafts. Only the editor can read submitted drafts, publish, or request changes.
- Each submission gets one decision, even if two arrive together.
- Drafts, comments, and published recipes stay after a reload or restart.

Use simple test accounts: Tara and Uma (contributors), and Eli (editor).

## Sample recipe

**Tomato Soup**

Ingredients: 6 tomatoes; 1 onion; 1 tablespoon oil; 500 ml water; 1 teaspoon salt.

1. Chop the tomatoes and onion.
2. Cook the onion in oil for 5 minutes.
3. Add the tomatoes, water, and salt. Simmer for 20 minutes.
4. Blend until smooth.

## Build and check

Give each person their own browser session (a window with a separate sign-in). Keep one more signed out.

1. Tara tries to submit Tomato Soup with no steps. It is refused. She adds them and saves. Eli's review list is empty. Tara submits, and Eli sees it. Tara cannot edit it. The signed-out session sees no recipes.
2. Eli requests changes with a blank comment and is refused. He then writes "Say how long to blend." Tara changes step 4 to "Blend for 1 minute until smooth." and submits. From her session, send a request straight to the server (skipping the page) to publish it. It is refused. Eli publishes. The signed-out session sees the new step 4.
3. Tara changes 500 ml to 600 ml and submits. Readers still see 500 ml. From Uma's session, send requests straight to the server to read and to edit Tara's draft. Both are refused. Restart the server: readers see 500 ml, and Eli still has the update to review.
4. In two sessions as Eli, at the same moment, publish the update in one and request changes ("Check the salt.") in the other. Exactly one succeeds. If publishing wins, readers see 600 ml. Otherwise they see 500 ml, and Tara sees the comment.

## Hints

- The published text and the text being edited are two different things.
- How will the server know whether a submission already has a decision?

## Extra challenge

Let readers view earlier published versions of a recipe, with their publish dates.
