# 16. Enrollment Sheet Normalizer

Turn a repeated enrollment sheet into linked tables.

**Time:** about 9–13 hours

Before you start, you should know primary and foreign keys.

## What to build

- Key people by student ID and subjects by course code.
- Collapse identical enrollments.
- Reject any student ID mapped to conflicting names until repaired.
- Preserve input row IDs for rejected rows.

## Sample fixture

Use [enrollments.csv](enrollments.csv). Its row_id column stores the original row order.

## Build and check

1. Find one duplicated enrollment for S1 and ART in rows 1 and 2.
2. Detect the S3 name conflict in rows 4 and 5; reject both rows.
3. Load students S1 and S2, courses ART and BIO, and two unique enrollments.
4. Change row 5 name to Nia: load three students, two courses and four unique enrollments.

## Hints

- Inspect identity conflicts before collapsing enrollment pairs.

## Extra challenge

Export a stable map of input rows to stored enrollment keys.
