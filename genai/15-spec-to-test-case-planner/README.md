# 15. Spec to Test Case Planner

Build a tool that suggests test cases for an event signup spec (a written list of rules) and names the rule behind each one. It helps a student team see what to test and which questions are still open.

**Time:** about 7–10 hours

Before you start, you should know how to ask a language model for a list of records, write a function with a few conditions, and compare its result with a claimed result. Any local or hosted model is fine.

## What to build

- Show the spec below. Let the user switch R5 off; the other rules stay on.
- Ask for `cases`, each with `title`, `seats_taken` (0–20), `email` (may be empty), `already` (`none`, `seat`, or `waitlist`), `expected`, `rule_ids`, and `question` (text or null).
- `expected` is `seat`, `waitlist`, `existing`, `invalid_email`, or `unspecified`.
- Calculate `expected` in code, in this order: invalid email gives `invalid_email`; an earlier signup gives `existing` if R5 is on, otherwise `unspecified`; fewer than 20 taken seats gives `seat`; otherwise `waitlist`.
- Require the deciding rule: R1, R5, R3, or R4 respectively. `unspecified` cites R2 and needs a question. All cited rules must be switched on.
- Reject impossible setups: `already: seat` with 0 seats taken, or `already: waitlist` with fewer than 20. Retry a failing reply once, then show each failure.

## Sample spec

| ID | Rule |
| :--- | :--- |
| R1 | Email is required, with one `@`, text on both sides, and no spaces. |
| R2 | One email address holds at most one seat. |
| R3 | The event has 20 seats. A new signup gets a free seat. |
| R4 | When all 20 are taken, a new signup joins the waitlist. |
| R5 | Signing up again, even on another device, shows the existing seat or waitlist place. |

## Build and check

1. Ask for cases covering a normal signup, an invalid email, the last free seat, and a full event. Check for `seat` below 19, `invalid_email`, `seat` at exactly 19, and `waitlist` at 20. Report any missing kind.
2. Feed your validator two made-up cases: one with 20 taken, a new valid email, and `expected: seat`; another citing R9. Reject both.
3. Check this case: 5 taken, `ana@example.test`, `already: seat`, `expected: existing`, citing R5. It must pass.
4. Switch R5 off. The step 3 case must now fail. Change it to `unspecified`, cite R2, and ask "What should a second attempt show?" It passes and appears under Open questions. Generate again and check that no case expects `existing`.

## Hints

- Your code is the answer key. The model only proposes cases.
- One seat per email says what cannot happen, not what the person sees.

## Extra challenge

Show every rule that no accepted case cites.
