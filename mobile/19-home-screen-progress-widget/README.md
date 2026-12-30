# 19. Home-Screen Progress Widget

Show reading progress in a native widget and link back to the app.

**Time:** about 12–17 hours

Before you start, you should know shared local data and one toolkit's widget extension.

## What to build

- Publish one atomic snapshot with pages and goal.
- Show a placeholder when none exists.
- Use refresh requests without assuming exact time.
- Handle invalid snapshots without crashing.

## Sample fixture

Snapshots: 12/30 at revision 1, 27/30 at revision 2, and invalid negative pages. Use app and widget test previews.

## Build and check

1. Install the widget with empty shared storage and see the placeholder.
2. Publish revision 1 and preview 40%.
3. Publish revision 2 and simulate a widget reload: see 90%.
4. Give the widget the invalid snapshot: show placeholder, then confirm tapping the valid widget opens progress in the app.

## Hints

- Read all display fields from one snapshot revision.

## Extra challenge

Support tiny and large widgets with different layouts.
