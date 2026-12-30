# 26. Survey Builder and Results

Build a tool where staff publish surveys and compare answers between groups. It helps them see whether different people want different things.

**Time:** about 18–26 hours

Before you start, you should know how to save forms with a changing set of questions, count records with filters, and limit actions by user role.

## What to build

- Staff draft a survey with ordered questions: single choice (2–5 different options) or text (up to 500 characters), each required or optional. Blanks are rejected.
- Publishing opens the survey and locks its questions. Respondents cannot see drafts.
- A missing required answer is named, typed answers stay, and nothing is saved.
- The server rejects unknown options, long text, and second submissions, even simultaneous ones.
- A response takes its group from the account, never from the browser.
- Only staff see results: total responses, a count for every option including zero, and nonblank comments, filtered by All, Day, or Evening.
- Surveys and responses stay after a reload or restart.

Use simple test accounts: Farah (staff), Gus and Hana (Day), and Ito and Jill (Evening).

## Sample survey

"Library hours" has two questions:

1. "When should the library open on Saturdays?" Required. Options: 8:00, 10:00, 12:00.
2. "Anything else?" Optional text.

| Respondent | Opening time | Comment |
| :--- | ---: | :--- |
| Gus | 10:00 | More seats, please |
| Hana | 8:00 | (blank) |
| Ito | 10:00 | Open later |

## Build and check

Give each person a separate browser session (a window with its own sign-in).

1. A draft with options 10:00 and 10:00 is rejected. Farah saves the sample as a draft, and Gus cannot see it. She publishes it, and Gus can. A direct request to change a question is rejected.
2. Gus types his comment and submits without a time. The page names the missing question, keeps the comment, and saves nothing. He picks 10:00 and submits. Enter Hana's and Ito's responses.
3. Farah sees counts for 8:00, 10:00, 12:00. All: 1, 2, 0 (total 3), with two comments. Day: 1, 1, 0 (total 2). Evening: 0, 1, 0 (total 1).
4. Send these straight to the server (skipping the page): a second response from Gus, "9:00" from Jill, and Jill asking for results. All are rejected. Then, in two sessions as Jill, submit 12:00 at the same moment, adding group "Day" to both requests. Exactly one is saved, as Evening. All shows 1, 2, 1 (total 4). Evening shows 0, 1, 1 (total 2). Restart the server and check again.

## Hints

- Save questions, options, and answers as data, not as fixed columns for this one survey.
- Count from saved responses, so filters cannot drift from the totals.

## Extra challenge

Let staff publish a second version with an extra option, then compare the two versions without mixing up their answers.
