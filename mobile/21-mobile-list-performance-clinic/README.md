# 21. Mobile List Performance Clinic

Improve a native list that renders too much in one frame.

**Time:** about 13–18 hours

Before you start, you should know list components and basic profiling.

## What to build

- Generate 1000 local rows.
- Compare an eager baseline with a virtualized list.
- Preserve stable IDs and selection.
- Count mounted rows separately from unpredictable frame timings.

## Sample fixture

Create row IDs 1–1000 with comparable text and fixed row height. For the fixture use a viewport of 10 rows and overscan of 5 on either side, or implement that window in a test adapter.

## Build and check

1. Run the eager baseline and count 1000 active row components.
2. At the top of the optimized fixture see IDs 1–15 active and ten visible.
3. Scroll so ID 51 is first visible and see IDs 46–65 active. Select 55, scroll away and return; 55 stays selected.
4. Compare at least three real scroll recordings and report observed timing distributions alongside mount counts.

## Hints

- Measure a production-like build when collecting timing.

## Extra challenge

Check behavior with variable-height rows and image loading.
