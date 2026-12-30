# 08. Classroom Polling App

Build a polling app where a teacher asks a question and each student votes once. It helps a class choose fairly, with results shown only after voting ends.

**Time:** about 10–15 hours

Before you start, you should know how to save related records, check a user's role on the server, and block duplicate records.

## What to build

- A teacher can create a poll with a question and two to five different options. Blank or repeated entries are rejected.
- A poll moves from **Draft** to **Open** to **Closed**, never backward. Students cannot see drafts.
- Each student gets one final vote per poll and can see their own choice.
- While a poll is Open, students get no counts, not even hidden in the page data. The teacher sees only how many have voted.
- After closing, everyone sees each option's count, including zero, and the total.
- The server lets only the teacher create, open, or close polls. It rejects second votes, even if sent together, and votes when a poll is not Open.
- Polls and votes stay after a reload or restart.

Use simple test accounts: Ms. Rao (teacher), and Asha, Ben, Chen, and Dina (students).

## Sample polls

| Poll | Question | Options |
| :--- | ---: | ---: |
| Club day | What should we do on Friday? | Art, Music |
| Class trip | Where should we go? | Museum, Zoo, Park |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Ms. Rao saves Club day as a draft, and Asha sees no poll. A poll with the options Art and Art is rejected. Ms. Rao opens Club day. Asha reloads and sees it.
2. Asha votes Art, Ben votes Music, and Chen votes Music. From Asha's session, send a vote for Music straight to the server (skipping the page). It is rejected. Asha sees Art and no counts. Ms. Rao sees 3 voters. Restart the server and check again.
3. Ms. Rao closes Club day. From Dina's session, send a vote for Art straight to the server. It is rejected. Everyone sees Art 1, Music 2, total 3.
4. Ms. Rao creates and opens Class trip. From Asha's session, send a request straight to the server to close it. It stays Open. In two sessions as Ben, vote Zoo in both at the same moment. Dina votes Park. Close the poll. It shows Museum 0, Zoo 1, Park 1, total 2.

## Hints

- Decide what each role may receive in each poll state.
- Checking before saving may not be enough when two votes arrive together.

## Extra challenge

Support a poll with several questions, submitted all at once.
