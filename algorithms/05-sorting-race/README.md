# 05. Sorting Race

Build a tool that sorts the same records in three ways and counts the work each way does. It helps a student choose a method using evidence.

**Time:** about 7–10 hours

Before you start, you should know functions, lists, loops and recursion (a function that calls itself).

## What to build

- Sort records by score, lowest first. Do not use a built-in sort. All methods compare through one function that adds 1 to a counter each time.
- **Insertion sort:** from the second record on, move the record left while the one before it has a strictly higher score.
- **Merge sort:** the left half gets `n ÷ 2` records, rounded down. Sort both halves, then repeatedly compare their front records. Take the left one on a tie. Copy leftovers without comparing.
- **Quick sort:** the pivot is the last record of the range. Set `i` to the range start. For each earlier position `j` in order, if its score is less than or equal to the pivot's, swap positions `i` and `j`, then add 1 to `i`. Finally swap `i` with the pivot. Sort the ranges on both sides.
- Print the order, the comparison count and whether the sort was stable (equal scores kept their input order). Empty and one-record lists use 0 comparisons.

## Sample records

| Name | Score | Name | Score |
| :--- | ---: | ---: | ---: |
| Asha | 72 | Gus | 85 |
| Ben | 85 | Hana | 72 |
| Chen | 60 | Ivan | 50 |
| Dina | 72 | Jo | 91 |
| Eli | 91 | Kim | 60 |
| Fay | 60 | Lea | 72 |

Input order is the left pair from top to bottom (Asha to Fay), then the right pair (Gus to Lea).

## Build and check

1. Write insertion sort. It uses 39 comparisons and gives: Ivan, Chen, Fay, Kim, Asha, Dina, Hana, Lea, Ben, Gus, Eli, Jo. It is stable.
2. Write merge sort. It gives the same order with 33 comparisons.
3. Write quick sort. It uses 28 comparisons and gives: Ivan, Fay, Chen, Kim, Hana, Dina, Asha, Lea, Ben, Gus, Jo, Eli. It is not stable for this input.
4. Sort the numbers 1 to 1024, already in order. Insertion uses 1023 comparisons, merge 5120 and quick 523776. Reverse the input: insertion uses 523776 and merge 5120. Your program must finish quick sort on sorted input without crashing.

## Hints

- If a count differs, print the list after each insertion, merge or split, and follow one by hand.
- Check stability from the input position of each record, not from names.

## Extra challenge

Pick the pivot with a seeded random generator (the same seed gives the same choices). Compare the counts on sorted input.
