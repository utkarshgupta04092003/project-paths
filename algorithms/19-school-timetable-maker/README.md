# 19. School Timetable Maker

Build a tool that makes a school timetable with no clashes, or shows that none exists. It helps a coordinator stop moving lessons around by hand.

**Time:** about 12–18 hours

Before you start, you should know recursion, sets and lists of records.

## What to build

- Read periods, teachers with the periods they are away, and lessons: class, subject, teacher, room and times needed.
- A class, teacher or shared room can hold only one lesson per period. `home` means the class's own room, which never clashes.
- An optional day rule forbids a class having the same subject twice in one day.
- Two lessons with the same class and subject are identical: swapping them is not a new timetable.
- `check FILE` lists every broken rule. `solve` prints one timetable or `no timetable`. `all` finds every timetable.
- Use backtracking (place a lesson, go on, undo it when stuck). Check rules as each lesson is placed, so no broken timetable is ever completed. If a teacher needs more periods than they have, name the teacher and place nothing.

## Sample school

Periods 1 and 2 are Monday; 3 and 4 are Tuesday. Rao teaches Maths, Sen English, Das Science, Iyer Art. Das is away in period 1, Sen in period 4.

| Class and subject | Times | Room |
| :--- | ---: | ---: |
| A Maths | 2 | home |
| A English | 1 | home |
| A Science | 1 | lab |
| B Maths | 1 | home |
| B English | 2 | home |
| B Science | 1 | lab |
| C Maths | 1 | home |
| C Science | 1 | lab |
| C Art | 2 | studio |

## Build and check

1. Write `check`. In periods 1 to 4, this passes with the day rule on: A `Maths, English, Science, Maths`; B `English, Maths, English, Science`; C `Art, Science, Maths, Art`. Swap B's periods 1 and 4: you get two "teacher away" errors, and with the day rule a third, for B's double English on Tuesday.
2. Write a slow version that tries all 1728 arrangements (12 per class). With the day rule off, 6 are valid, and C has Art in periods 1 and 4 in all of them.
3. Write the backtracking search. With the day rule off, `all` completes exactly those 6 timetables. With it on, exactly 3. The one from step 1 is among them.
4. Put Art and Science in one shared room: `no timetable`, because in period 4 both must run. Restore the rooms and make Rao also away in period 2: name Rao, who needs 4 periods but has 3, with zero placements.

## Hints

- Which lesson has the fewest possible periods right now? Try it first.
- Undo must restore every record that the placement changed.

## Extra challenge

Among all valid timetables, prefer the fewest free periods between a teacher's lessons on one day.
