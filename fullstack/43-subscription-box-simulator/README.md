# 43. Subscription Box Simulator

Build a pretend monthly box service with swaps, pauses, and fake payment messages. It helps a shop team rehearse ordering without charging anyone.

**Time:** about 32–45 hours

Before you start, you should know how to save related records, change several of them as one action, and check user roles on a server.

## What to build

- Each monthly box has two different items and a swap deadline. A subscriber sees their **next box**: the earliest one not yet Paid or Paused.
- A subscriber can swap an item in their own **Open** box, up to and including the deadline. The new item cannot already be in the box.
- **Pause from** a month marks that box and later ones **Paused**, if the deadline has not passed. **Resume** reopens only paused boxes whose deadlines have not passed.
- An operator sets the demo date and runs a month's checkout, only after its deadline. It creates one **checkout** (a pretend charge request) per Open box, never a second one.
- The operator sends fake payment events: event ID, checkout, and success or failure. Failure marks the box **Payment failed**, and a later success may still pay it. Success makes it **Paid** and creates one order with its items.
- Repeated event IDs change nothing. Once Paid, later events change nothing. Unknown checkouts are rejected.
- These rules hold for simultaneous requests and after a restart.

Use test accounts for Nia and Omar (subscribers) and Jo (operator). Never collect card details.

## Sample boxes

All boxes start Open. Other available item: Seed pack.

| Subscriber | May items (deadline 2027-05-10) | June items (deadline 2027-06-10) |
| :--- | :--- | :--- |
| Nia | Tea tin, Notebook | Oat soap, Candle |
| Omar | Oat soap, Seed pack | Tea tin, Notebook |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Set the date to 2027-05-01. Nia swaps Notebook for Candle in May. Her next box shows Tea tin and Candle. From Omar's session, send a swap for Nia's box straight to the server (skipping the page). It is rejected.
2. Nia pauses from June. On 2027-05-10, she swaps Candle for Seed pack successfully, but May checkout is refused. On 2027-05-11, another swap is rejected. Jo runs May checkout twice. There are exactly two checkouts.
3. Send EV-1, success for Nia, twice. Send EV-2, failure for Omar: his box shows Payment failed. In two sessions as Jo, send EV-3, success for Omar, at the same moment. Then send EV-4, success for Nia, and EV-5, failure for Nia. There are two orders, both boxes are Paid, and Nia's order contains Tea tin and Seed pack.
4. Restart and send EV-1 again. There are still two orders. On 2027-06-11, run June checkout: only Omar gets one. Nia resumes, but June stays Paused because its deadline passed. Running June checkout again adds nothing.

## Hints

- Remember which events have already been handled.
- An order should still show what was bought if the box data later changes.

## Extra challenge

Let a subscriber skip a single month without pausing later months.
