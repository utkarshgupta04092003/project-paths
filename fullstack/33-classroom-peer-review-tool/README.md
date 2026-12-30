# 33. Classroom Peer Review Tool

Build a tool where students review each other's essays without seeing names. It helps a class get fair feedback, released to everyone at the same time.

**Time:** about 18–26 hours

Before you start, you should know how to link records between users, limit what each role can read, and compare dates and times.

## What to build

- The teacher sets a deadline and creates first assignments: sort students by name, and each reviews the next student's essay. The last reviews the first. This step works only once.
- A reviewer sees only assigned essays, with no author name anywhere in the page or its data.
- A reviewer can submit and edit non-blank feedback while the time is before the deadline.
- Before the deadline, the teacher can remove or add an assignment. Nobody can review their own essay or hold the same essay twice. Feedback from a removed assignment is never released.
- At the deadline, authors can read feedback without reviewer names. With none, they see "No feedback received". Changes and new feedback are now rejected.
- The server enforces all access and time rules. Records stay after a reload or restart.

Add a test clock: a setting that the app uses as the current time.

## Sample class

Ms. Hart is the teacher. Start the clock at 2027-05-08 09:00 and set the deadline to 2027-05-10 17:00.

| Student | Essay title | Essay text |
| :--- | :--- | :--- |
| Ana | Rain Gardens | A rain garden soaks up water from a roof. |
| Bo | Night Markets | A night market gives small sellers a place. |
| Cy | Paper Maps | A paper map works without a battery. |
| Di | School Bells | A bell tells everyone when to move. |

## Build and check

Use separate browser sessions (windows with separate sign-ins).

1. As Ms. Hart, create assignments. Ana gets Bo's essay, Bo gets Cy's, Cy gets Di's, and Di gets Ana's. From Ana's session, send a request straight to the server (skipping the page) for Cy's essay. It is rejected.
2. Ana submits "Clear opening.", then edits it to "Clear opening. Check spelling." Bo submits "Add an example." Cy submits "Shorten the ending." Di submits nothing. From Bo's session, send a request straight to the server for feedback on his own essay. Nothing is returned.
3. Ms. Hart removes Bo from Cy's essay. Bo can no longer open it. Assigning it to Cy is rejected. Assigning it to Ana works, but assigning it to Ana again is rejected. Ana now has two essays. She submits "Good title." for Cy's.
4. Set the clock to 2027-05-10 17:00. Bo sees "Clear opening. Check spelling." Cy sees only "Good title." Di sees "Shorten the ending." Ana sees "No feedback received". From Di's session, send feedback on Ana's essay straight to the server. It is rejected. Restart and check that the results match.

## Hints

- Hiding a name on the page is not enough if the server still sends it.
- Store each assignment as its own record that feedback belongs to.

## Extra challenge

For a class of any size, give each student two reviews and each essay two reviewers.
