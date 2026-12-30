# 05. Attendance Trend Analyzer

Analyze four weeks of class attendance to show trends and who may need support. It helps a tutor act early.

**Time:** about 10–14 hours

Before you start, you should know grouped queries, common table expressions (named steps inside a query), and window functions (calculations across neighboring rows).

## What to build

- Store one entry per student and session: entry number, student, date, and status. Status is `P` present, `L` late, `A` absent, or `E` excused. Refuse other values.
- A correction is a new entry. The highest entry number for a student and date wins.
- Attendance rate is (P + L) divided by (P + L + A). Excused and missing sessions do not count. With nothing to count, show "no data", not 0.
- Report rates per student, per week for the class, and overall. Show each week's change from the week before, in percentage points.
- Find each student's longest run of absences across sessions in date order. Skip excused and missing sessions; they neither add to nor break a run.
- Flag a student whose rate is below 75% or whose run is 3 or more. Sort by rate, lowest first, then name.
- List student and session pairs with no entry.
- Calculate with full precision. Round only the shown values to one decimal place, halves up.

## Sample data

Sessions are Monday, Wednesday, and Friday. Week 1 begins 2030-06-03 and week 4 begins 2030-06-24. Each group of three letters is one week in that order. `-` means create no entry.

| Student | Week 1 | Week 2 | Week 3 | Week 4 |
| :--- | ---: | ---: | ---: | ---: |
| Ivy | PPP | PPL | PPP | PPP |
| Jon | PPP | PPA | PAA | AAP |
| Kai | PAP | APP | PAP | PPA |
| Lea | AAE | APP | PPP | PPP |
| Mo | PPP | EEE | PPP | PPP |
| Nia | PL- | PPA | APP | PPP |
| Omar | PPA | PPA | PPA | PPP |

## Build and check

1. Load one entry per letter. Expect 83 entries. The one missing pair is Nia on 2030-06-07.
2. Check class weeks: 78.9, 72.2, 76.2, and 85.7. Changes from week 2 are -6.7, +4.0, and +9.5. Overall is 78.5. Mo's week 2 is "no data".
3. Check flags, in order: Jon 58.3 (run 4), Kai 66.7 (run 1), Lea 72.7 (run 3). Omar is exactly 75.0 and not flagged.
4. Add an entry changing Kai on 2030-06-28 to `P`. Kai becomes 75.0 and leaves the list. Week 4 is 90.5, its change is +14.3, and overall is 79.7. Restart and check again.

## Hints

- Build the list of all expected sessions first, then attach entries to it.
- Pick the winning entry before calculating anything.
- To group absences into runs, consider what changes each time a student attends.

## Extra challenge

Draw a weekly line chart for any one student, leaving a gap for "no data".
