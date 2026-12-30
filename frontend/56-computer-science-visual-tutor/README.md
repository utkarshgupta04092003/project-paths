# 56. Computer Science Visual Tutor

Build a sorting tutor that helps a first-year student watch two methods work, one small step at a time.

**Time:** about 18–28 hours

Before you start, you should know how to write a sort using loops, draw a list on screen, and update the drawing when a value changes.

## What to build

- Offer the two methods and four lists below. Show the values, the pair being compared, and counts of comparisons and swaps.
- One comparison is one step. One swap is a separate step. Step 0 is the unsorted start. Mark the pair with a label or outline, not color alone.
- Provide Back, Forward, Play, Pause and “go to step”. Play moves one step per second and stops at the end. Reject a step that does not exist and stay put.
- Any step must look the same however you reach it, forwards, backwards or by jumping.
- A comparison view shows both methods at the same step number. The shorter run stays on its last step.
- Save the list, method and step across reloads, paused. If any is invalid, start with list A, insertion sort, step 0.
- Support keyboard use. At 360 pixels wide, nothing should scroll sideways.

**Insertion sort:** for each position from the second onward, compare the value with its left neighbor. Swap while the left one is larger. Stop at an equal or smaller neighbor, or at the start.

**Selection sort:** for each position except the last, treat it as the smallest so far. Compare each later value with the smallest so far, left to right. Only a strictly smaller value replaces it. Then swap it into place, only if it is elsewhere.

## Sample lists

| List | Values |
| :--- | ---: |
| A | 5, 2, 4, 1 |
| B | 1, 2, 4, 5 |
| C | 3, 1, 3, 2 |
| D | 7 |

## Build and check

1. Run insertion sort on A. There should be 11 steps, ending at 1, 2, 4, 5 with 6 comparisons and 5 swaps. At step 7, expect 2, 4, 1, 5 with 4 comparisons and 3 swaps.
2. Run selection sort on A: 7 steps, 6 comparisons, 1 swap. In the comparison view at step 4, insertion shows 2, 4, 5, 1 and selection shows 1, 2, 4, 5.
3. On B, insertion takes 3 comparisons and no swaps. Selection takes 6 and none. On C, both take 8 steps: insertion 5 comparisons and 3 swaps, selection 6 and 2. D has 0 steps, with Forward disabled.
4. Load A with insertion sort. Jump to step 7, go back to step 2, then play to the end. Expect the same final counts as check 1. Try steps −1 and 12. Jump to 7 and reload. Then repeat one jump using only the keyboard, at 360 pixels wide.

## Hints

- Produce the full list of steps first. Let the screen only display them.
- Copy the values into each step, or rebuild them from the start.
- Both methods can produce steps in the same shape.

## Extra challenge

Let users enter their own list of numbers, and reject anything that is not a number.
