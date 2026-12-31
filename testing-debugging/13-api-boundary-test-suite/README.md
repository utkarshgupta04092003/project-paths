# 13. API Boundary Test Suite

Test a small lending API (a service that programs call over HTTP) at the edges of every rule. Such tests stop bad data from being saved and keep a library's loan list true.

**Time:** about 8–12 hours

Before you start, you should know HTTP methods and status codes, JSON and how to write tests.

## What to build

A test suite that sends real requests to a local server, and a fixed server. Rules:

- `POST /loans` takes `id`, `member` and `days`. Extra fields are ignored. A body that is not a JSON object gives 400 `bad_json`.
- `id` is `L` and then 1 to 3 digits. `member` is text of 1 to 20 characters after removing outer spaces; store it trimmed. `days` is a whole number from 1 to 14.
- Bad fields give 400 with their names, in the order above.
- Then a used ID gives 409 `duplicate`, and a member with 3 loans gives 409 `limit`. Success gives 201 and the loan.
- `GET /loans` gives 200 and all loans, sorted by ID as text (`L10` comes before `L2`).
- `DELETE /loans/{id}` gives 204, or 404 for an unknown ID.
- A rejected request changes nothing. `POST /test/reset` empties the store.

## Sample server code

```text
loans = empty map, listed in the order added

POST /loans(body):
    if body is not a JSON object: return 400 bad_json
    bad = []
    if id is not text of "L" + 1 to 4 digits: add "id"
    if member is not text of length 1 to 20: add "member"
    if days is not a whole number, or days < 1 or days >= 14: add "days"
    if bad is not empty: return 400 bad
    if id in loans: return 409 duplicate
    loans[id] = {id, member, days}
    if number of loans with this member > 3: return 409 limit
    return 201 loans[id]
GET /loans: return 200 all values of loans
DELETE /loans/{id}: remove id if present; return 204
POST /test/reset: empty loans; return 204
```

## Build and check

1. Build the server. Reset, post `L1`, `Ada`, 7 days: 201, and `GET` shows one loan.
2. Test one change to that request at a time, resetting before each. IDs `L999`, `L1000`, `l1`, `L`. Members `B`, 20 letters, 21 letters, empty, three spaces, ` Ada `. Days 1, 14, 0, 15, 2.5, text `3`, missing. With the first request that makes 18 cases: 7 should give 201 and 11 should give 400. For each 201, also check the returned loan. The sample server fails 4: three by status code, and one because the member is not trimmed.
3. Reset and post, all for 7 days: `L2` Ada, `L10` Ada, `L1` Bo, `L3` Ada, `L4` Ada. The last gives 409 `limit`, and `GET` shows `L1`, `L10`, `L2`, `L3`. Then `L2` for Cy gives 409 `duplicate`, deleting `L99` gives 404, deleting `L2` gives 204, and posting `L4` for Ada now gives 201.
4. Find all six faults and fix them. All tests pass twice in a row and in reverse order.

## Hints

- After every rejected request, call `GET` and compare the whole list.
- For each limit, try the last good value and the first bad one.

## Extra challenge

Send 10 requests at once for one new ID. Prove that exactly one gets 201.

## Check your findings

| Test | Right | Wrong |
| :--- | ---: | ---: |
| `id` is `L1000` | 400 | 201 |
| `member` is three spaces | 400 | 201 |
| `days` is 14 | 201 | 400 |
| Fourth loan for Ada, then `GET` | 3 Ada loans | 4 Ada loans |
| Delete unknown `L99` | 404 | 204 |
| Order after step 3 posts | `L1` first | `L2` first |

The missing trim also stores ` Ada ` with its spaces, as if it were another member.
