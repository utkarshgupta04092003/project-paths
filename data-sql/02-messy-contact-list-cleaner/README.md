# 02. Messy Contact List Cleaner

Turn a messy contact list into a clean one with no repeated people. It helps a club secretary send each member one notice instead of three.

**Time:** about 6–9 hours

Before you start, you should know how to read a CSV (comma-separated text) file, work with text in code or SQL, and load rows into database tables.

## What to build

- Load the file unchanged into a raw table, then write clean contacts to a second table.
- Names: trim the ends, reduce repeated spaces to one, and capitalize only the first letter of each word.
- Emails: trim and lowercase. A valid email has no spaces, exactly one `@` with text before it, and a dot inside the part after it (not first or last).
- Phones: remove spaces, hyphens, dots, and parentheses. A valid phone is exactly 10 digits.
- A blank or invalid email or phone is stored as empty. Reject a row with no name (`no_name`), or with no valid email and no valid phone (`no_contact`). Record a warning for each nonblank invalid value on a kept row.
- Rows are the same person if they share a valid email or phone. Links chain: if A matches B and B matches C, all three are one. Keep the lowest ID and its name. Fill its empty fields from the others in ID order.
- List each different email or phone that lost as a conflict: contact ID, field, value. List it once.
- Running the cleaner again on the same file gives the same tables, with no extra rows.

## Sample file

```csv
id,name,email,phone
1,  asha   rao ,Asha.Rao@Example.com,555-010-0001
2,ASHA RAO,asha.rao@example.com,
3,Ben Ortiz,ben@example,555 010 0002
4,ben ortiz,ben.o@example.com,(555) 010-0002
5,Carla Diaz,carla@example.com,555.010.0003
6,carla diaz,,555-010-0004
7,Carla D,carla@example.com,5550100004
8,,x@example.com,555-010-0008
9,Dev Shah,dev.shah.example.com,12345
10,Elif Kaya,ELIF@EXAMPLE.COM,555 010 0010
11,Farid Noor,,555-010-0011
12,Gita Sen,gita@example.com,555-010-001
13,Hugo Lin,hugo@@example.com,555 010 0013
```

## Build and check

1. Load 13 raw rows. Clean the values. Expect 2 rejected rows: 8 (`no_name`) and 9 (`no_contact`). Warnings are rows 3 and 13 for email and row 12 for phone.
2. Merge matches. Expect 7 contacts, with IDs 1, 3, 5, 10, 11, 12, and 13.
3. Check the fields. Contact 3 has `ben.o@example.com` and `5550100002`. Contact 5 is Carla Diaz with `5550100003`, and the only conflict is `5, phone, 5550100004`. Contacts 11 and 13 have no email. Contact 12 has no phone.
4. Run again and get the same result. Add `14,Elif Noor,elif@example.com,555 010 0011` and run. It links 10 and 11, giving 6 contacts. Contact 10 keeps `5550100010`, and a second conflict appears: `10, phone, 5550100011`.

## Hints

- Clean first, then compare.
- One pass over pairs may miss a chain. Repeat until no group changes.

## Extra challenge

Add a review list that lets a person split a wrong merge and remembers that choice on the next run.
