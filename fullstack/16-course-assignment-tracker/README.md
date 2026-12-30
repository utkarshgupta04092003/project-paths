# 16. Course Assignment Tracker

Build a site where students hand in a text file and a teacher returns private feedback. It helps a teacher see who has submitted and helps students find their results.

**Time:** about 20–28 hours

Before you start, you should know how to upload and download files, save related records, and check on the server who may read each one.

## What to build

- The teacher creates an assignment with a title and due date and time. A student can upload one file for it, up to and including the due time.
- Accept only files whose names end in `.txt`, holding 1 to 1,000 bytes. A refused upload saves nothing.
- The teacher sees every student as **Submitted**, with the upload time, or **Not submitted**.
- The teacher can save a score (a whole number from 0 to 10) and a comment, then share them. Students see nothing until feedback is shared.
- A student can see and download only their own submission and shared feedback. The server enforces this for pages, data, and file addresses.
- The teacher can set the app's demo time, used as "now".
- Files, feedback, and the demo time stay after a reload or restart.

Use simple test accounts: Ms. Rao (teacher), and Asha, Ben, Chen, and Dina (students).

## Sample assignment and files

Title: **My favorite place**. Due: 2027-08-10 17:00.

| File | Contents |
| :--- | :--- |
| `asha.txt` | `The library is quiet.` |
| `ben.txt` | `The park has tall trees.` |
| `empty.txt` | nothing (0 bytes) |
| `limit.txt` | the letter `a` 1,000 times, no line break |
| `big.txt` | the letter `a` 1,001 times, no line break |
| `notes.pdf` | a copy of `asha.txt` with this name |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Ms. Rao sets the time to 2027-08-10 16:00 and creates the assignment. Asha tries `empty.txt`, `big.txt`, and `notes.pdf`; all are refused. Asha uploads `asha.txt` and Ben uploads `ben.txt`. A second upload by Asha is refused. Ms. Rao sees Asha and Ben Submitted at 16:00, and Chen and Dina Not submitted.
2. Ms. Rao tries a score of 11 for Asha and is refused. She saves 8 and "Clear. Add one detail." Asha sees no feedback. Ms. Rao shares it, and Asha sees both.
3. From Ben's session, send requests straight to the server (skipping the page) to download Asha's file, read her feedback, and set his own score to 10. All are refused. Asha's file address also fails when signed out.
4. Set the time to 17:00. In two sessions as Chen, upload `limit.txt` at the same moment. Exactly one submission is saved. Set the time to 17:01. Dina's upload is refused. Restart the server: three students are Submitted, Dina is not, and each download matches its original.

## Hints

- A hard-to-guess file address is not a permission check.
- Check the file on the server, not only in the upload form.

## Extra challenge

Let students replace a file before the due time, while keeping earlier versions for the teacher.
