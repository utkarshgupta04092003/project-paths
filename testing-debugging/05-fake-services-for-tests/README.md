# 05. Fake Services for Tests

Test a bike shop's pickup reminders with fakes: small stand-ins for the clock, message service and database. You can check rare failures without waiting or sending anything.

**Time:** about 11–15 hours

Before you start, you should know how to write tests, handle errors, and pass an object or function into other code so a test can replace it.

## What to build

- A fake clock you can set, in minutes. Day 0 midnight is 0 and a day has 1440 minutes.
- A fake sender that records calls and follows a script per contact: `ok`, `busy`, `rejected` or raise an error.
- A fake store that records saves and returns copies of jobs, as a database would.
- Reminder rules: send only from 09:00 (minute 540) up to, but not including, 18:00 (1080). A job is due when it is at least 1440 minutes past `readyAt`, not reminded and not failed. Handle jobs by `readyAt`, then ID.
- `ok` marks reminded. `rejected` marks failed, with no retry. `busy` or a raised error allows at most 3 tries in one run; after that the job waits for a later run.
- Save each job right after its result, before sending the next. Return counts of sent, failed and waiting.

## Sample jobs and code

All jobs start with `reminded` and `failed` false.

| ID | Name | Contact | readyAt |
| :--- | ---: | ---: | ---: |
| J1 | Ana | c-ana | 600 |
| J2 | Bo | c-bo | 600 |
| J3 | Cy | c-cy | 660 |

`mod` is the remainder. Ranges include both ends. A raised error that is not caught stops the function.

```text
function remindAll(clock, sender, store):
    now = clock.now()
    m = now mod 1440
    counts = {sent:0, failed:0, waiting:0}
    if m < 540 or m > 1080: return counts
    jobs = store.all() that are not reminded, not failed,
           and have now - readyAt > 1440
    sort jobs by readyAt, then ID
    for job in jobs:
        for try from 0 to 3:
            result = sender.send(job.contact,
                     "Hi " + job.name + ", your bike is ready.")
            if result == "ok": leave this inner loop
        if result == "ok":
            job.reminded = true
            counts.sent = counts.sent + 1
        else if result == "rejected":
            job.failed = true
            counts.failed = counts.failed + 1
        else:
            counts.waiting = counts.waiting + 1
    for job in jobs: store.save(job)
    return counts
```

## Build and check

1. Build the fakes and type the code. At minute 2160 (day 1, 12:00), with every reply `ok`, expect 3 sent and calls to c-ana, c-bo, c-cy. A second run sends nothing.
2. Test the time limits: minutes 2040 and 2520. Test a contact that is always busy, one always rejected, and one that raises. Also check the order of sends and saves in one shared log. Find six faults.
3. Fix them. At 2040 only J1 and J2 are sent. At 2520 nothing is sent. With J1 alone at 2160, always busy gives 3 calls and always rejected gives 1. With all three jobs at 2160 and every reply `ok`, the log alternates send, save.
4. Reset. Script c-ana as busy, busy, ok; c-bo as rejected; c-cy always raises. At 2160 expect 1 sent, 1 failed, 1 waiting and 7 calls. Change c-cy to ok and run at 2220: 1 sent with 1 call. Run again: all counts are 0.

## Hints

- A fake should be simple enough that you trust it without testing it much.
- Assert on calls and saved data, not only on returned counts.

## Check your findings

Each row starts with fresh jobs. Replies are `ok` unless stated.

| Setup | Right | Wrong |
| :--- | ---: | ---: |
| Minute 2040 | 2 sent | 0 sent |
| Minute 2520 | 0 calls | 3 calls |
| J1 only, 2160, always busy | 3 calls | 4 calls |
| J1 only, 2160, always rejected | 1 call | 4 calls |
| 2160, c-bo always raises | 2 sent, 1 waiting | run crashes |
| 2160, read the log | J1 saved before c-bo is called | all saves last |

The last fault matters when a run crashes: an already sent reminder is not saved and goes out again.

## Extra challenge

Make the store fail on one save. Write down what guarantee you can still give, and test it.
