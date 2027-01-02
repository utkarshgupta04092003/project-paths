# 28. Skills Match Report

Build a report that shows which teams have every skill a project needs, and what the others lack. It helps a coordinator hand out work.

**Time:** about 8–11 hours

Before you start, you should know joins, grouped queries and `NOT EXISTS` (a test that a subquery finds nothing).

## What to build

- A skill row counts if its member is `active` and `valid_until` is blank or on or after the report date.
- A team has a skill at the highest counting level among its members. Repeated rows add nothing.
- If a project lists one skill twice, the higher minimum applies.
- A team **matches** a project if it has every needed skill at the minimum level or above. Members may cover different skills. This "all of them" question is called **relational division**.
- A project that needs nothing is matched by every team, including one with no members.
- For each team that does not match, list the missing or too-weak skills in A to Z order.
- A match is **exact** if the team also has no counting skill outside the project's list.
- A **solo** match is one active member who meets all needs alone, with or without a team.
- The report date is an input.

## Sample data

Files: [teams.csv](teams.csv), [members.csv](members.csv), [skills.csv](skills.csv), [projects.csv](projects.csv), [needs.csv](needs.csv).

## Build and check

Use report date `2027-05-01` for steps 1 to 3.

1. Build each team's skills. Red has SQL 3 and Python 2. Blue has SQL 3 only. Green has Python 3 and Design 2. Gold has none.
2. Report matches. Of 16 team and project pairs, 8 match:

| Project | Matching teams | Exact teams | Solo members |
| :--- | ---: | ---: | ---: |
| Shop | Red | Red | M7 |
| Report | Red, Blue | Blue | M1, M3, M7 |
| Lab | Green | Green | M5 |
| Tour | Red, Blue, Green, Gold | Gold | M1, M2, M3, M4, M5, M7 |

3. Show the gaps. For Shop: Blue lacks Python; Green lacks SQL; Gold lacks Python and SQL. For Lab: Red lacks Design; Blue and Gold lack Design and Python.
4. Change only the report date. On `2027-04-30`, Blue also matches Shop. On `2027-05-02`, no team matches Shop, and Red becomes an exact match for Report.

## Hints

- Say it as "there is no needed skill that the team lacks", then write that.
- A method that counts matched skills needs care with repeats and with Tour.
- Start from every team and project pair, so that nothing disappears.

## Extra challenge

For a project that no team matches, find every pair of teams that can do it together, listing no pair where one team was enough.
