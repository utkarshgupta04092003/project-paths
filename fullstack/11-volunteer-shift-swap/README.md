# 11. Volunteer Shift Swap

Build a shift calendar where volunteers trade shifts with a coordinator's approval. It helps a team change plans without losing track of who is working.

**Time:** about 18–24 hours

Before you start, you should know how to save related records, check the signed-in user's role on the server, and update several records as one action (all succeed or none do).

## What to build

- Everyone signed in sees all shifts and holders in date order. A volunteer with no shifts sees a clear empty message under "My shifts".
- A volunteer can ask to swap one of their shifts for another volunteer's shift. The request is **Asked**, then the other volunteer agrees (**Agreed**) or declines (**Declined**).
- The coordinator approves (**Approved**) or rejects (**Rejected**) an Agreed request. Asked and Agreed requests are open, and both shifts show **Pending** to the two volunteers.
- Approval changes both holders at once. Every other open request using either shift becomes **Out of date** and can no longer be approved.
- The server lets only the asked volunteer agree or decline, and only the coordinator approve or reject. It refuses a shift you do not hold, a swap with yourself, and a repeat of an open request for the same two shifts.
- If two approvals that share a shift arrive together, only one succeeds. Shifts and requests stay after a reload or restart.

Use simple test accounts: Sam (coordinator), and Alex, Bea, and Cara (volunteers).

## Sample shifts

Each shift runs from 09:00 to 12:00.

| Shift | Date | Holder |
| :--- | ---: | ---: |
| S1 | Friday 2027-04-02 | Alex |
| S2 | Saturday 2027-04-03 | Bea |
| S3 | Sunday 2027-04-04 | Cara |
| S4 | Friday 2027-04-09 | Alex |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Alex asks to swap S1 for S2. Alex and Bea see S1 and S2 as Pending. Alex's repeat is refused. Then Cara asks to swap S3 for S2. Both requests are Asked.
2. From Alex's session, send a request straight to the server (skipping the page) to approve his own request. It is refused. Bea agrees to both requests. Sam sees two Agreed requests, and no holder has changed.
3. Sam approves Alex's request. Alex now holds S2 and S4, Bea holds S1, and Cara holds S3. Cara's request is Out of date. From Sam's session, send its approval straight to the server. It is refused. Restart the server and check the same holders.
4. Alex asks to swap S4 for S3. Bea asks to swap S1 for S3. Cara agrees to both. In two sessions as Sam, approve one in each at the same moment. Exactly one is Approved and the other is Out of date. If Alex's wins, Alex holds S2 and S3, Bea holds S1, and Cara holds S4. If Bea's wins, Alex holds S2 and S4, Bea holds S3, and Cara holds S1.

## Hints

- Save with each request who held each shift when it was made.
- What could change between the coordinator loading the page and clicking Approve?

## Extra challenge

Let a volunteer ask someone to take a shift without giving one back, with the same two approvals.
