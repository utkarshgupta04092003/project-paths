# 16. Enrollment Sheet Normalizer

Turn one wide, repetitive spreadsheet of course sign-ups into linked tables, and report every contradiction in it. It helps a school office fix its records before trusting them.

**Time:** about 10–14 hours

Before you start, you should know primary and foreign keys (a row's identifier, and a link to another row) and grouped queries.

## What to build

- Normalize (store each fact once) into students, teachers, courses, offerings (one course in one term, with its teacher) and enrollments (one student in one offering, with a grade).
- Trim spaces. Make student IDs, teacher IDs and course codes upper case.
- Every field except `grade` is required. Reject a row with a blank one first; it takes no part in later checks.
- Then check all remaining rows together for contradictions: one student ID or teacher ID with two names; one course code with two titles; one course and term with two teachers; one student, course and term with two grades (blank counts as its own value).
- Reject every row that shares the contradicting key, and list all reasons for each.
- Identical accepted rows count once. Each load rebuilds the tables from the whole file, so loading twice changes nothing.
- A view (a saved query) must rebuild the flat sheet from your tables.

## Sample data

File: [enrollments.csv](enrollments.csv).

```csv
row_id,student_id,name,course_code,title,teacher_id,teacher,term,grade
1,S1,Ada,ART,Drawing,T1,Okafor,2027A,B
2,S1,Ada,ART,Drawing,T1,Okafor,2027A,B
3,S2,Bo,ART,Drawing,T1,Okafor,2027A,A
4,S1,Ada,BIO,Biology,T2,Silva,2027A,A
5,s2,Bo,bio,Biology,T2,Silva,2027A,
6,S3,Nia,ART,Drawing,T1,Okafor,2027A,C
7,S3,Noa,BIO,Biology,T2,Silva,2027A,B
8,S4,Raj,CS,Coding,T3,Chen,2027A,A
9,S4,Raj,ART,Drawing,T1,Okafor,2027B,B
10,S5,Mei,ART,Drawing,T2,Silva,2027B,A
11,S5,Mei,CS,Coding,T3,Chen,2027A,B
12,S5,Mei,CS,Coding,T3,Chen,2027A,A
13,S1,Ada,CS,Coding,T3,Chen,2027B,B
14,S2,Bo,CS,Coding,T3,Chen,2027B,B
15,S4,Raj,BIO,Biology,T2,Silva,2027B,
16,S2,Bo,BIO,Biology,T2,Silva,2027B,A
17,,Kim,ART,Drawing,T1,Okafor,2027A,A
18,S5,Mei,BIO,Biology,T2,Silva,2027A,C
19,S6,Lou,CS,Programming,T3,Chen,2027A,B
```

## Build and check

1. Validate. Reject 11 rows: 17 (blank); 6, 7 (S3's name); 9, 10 (ART 2027B teachers); 8, 11, 12, 13, 14, 19 (CS titles). Rows 11 and 12 also have a grade conflict.
2. Load the rest. Expect 4 students, 2 teachers, 2 courses, 3 offerings and 7 enrollments.
3. In the file, change row 7's name to Nia, row 10's teacher to `T1,Okafor`, row 12's grade to B, and row 19's title to Coding. Reload. Only row 17 is rejected. Expect 6 students, 3 teachers, 3 courses, 6 offerings, 16 enrollments, and 16 rows in the view.
4. Append `20,S6,Lou,BIO,Biology,T2,Sylva,2027B,A` and reload. T2 now has two names, so rows 4, 5, 7, 15, 16, 18 and 20 are rejected, plus row 17. Expect 6 students, 2 teachers, 2 courses, 4 offerings and 10 enrollments.

## Hints

- Load everything into a plain staging table (a holding area) first.
- Find the bad keys for every rule before removing any row.

## Extra challenge

Accept a corrections file that changes named cells by row ID, keeping the original sheet untouched.
