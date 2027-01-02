# 15. Focus Session Blocker

Build an extension that blocks distracting pages during study hours. It helps students stay on task, while still allowing a short, deliberate break.

**Time:** about 14–18 hours

Before you start, you should know extension storage, alarms (timers that can wake the extension) and URL parts.

## What to build

- Block with declarativeNetRequest (rules the browser itself applies to page loads). Send blocked pages to your own page, which names the blocking entry. Open pages are checked only when reloaded.
- An entry matches an address that, without `http://`, starts with it. The longest matching entry wins; a tie between block and allow means allow. No match means allowed.
- Block only in scheduled hours or a manual "focus for N minutes" session. Start times are included, end times are not. An overnight period belongs to its starting day.
- Unlock frees the winning block entry for 5 minutes. It needs a reason of at least 10 characters. Allow 2 successful unlocks per day.
- A "pretend now" setting freezes the clock for tests. Rules must follow it at once.
- Permissions: `declarativeNetRequestWithHostAccess` (rules), `storage`, `alarms` (schedule changes). Host permissions: only `http://localhost/*` and `http://127.0.0.1/*`.

## Sample rules and pages

```json
{"schedule":[
  {"days":["Mon","Tue","Wed","Thu","Fri"],"from":"09:00","to":"12:00"},
  {"days":["Fri"],"from":"22:00","to":"01:00"}],
 "block":["localhost:8000/games/","localhost:8000/video/",
   "127.0.0.1:8000/","127.0.0.1:8000/help/"],
 "allow":["localhost:8000/games/chess/","localhost:8000/video/talk",
   "127.0.0.1:8000/docs/","127.0.0.1:8000/help/"]}
```

Serve these files on port 8000, each containing only `<h1>Test</h1>`: `games/snake.html`, `games/chess.html`, `games/chess/board.html`, `video/cats.html`, `video/talk.html`, `docs/a.html`, `help/a.html`, `feed.html`, `work.html`. Use `localhost` for games, video and work, and `127.0.0.1` for the rest.

## Build and check

1. Pretend Monday 2027-03-01 10:00. Blocked: snake, chess.html, cats and feed. Allowed: board, talk, docs, help and work. Snake names `localhost:8000/games/`.
2. Open the snake address again at each time. Monday: 08:59 open, 09:00 blocked, 11:59 blocked, 12:00 open. Friday 03-05: 00:30 open, 22:00 blocked. Saturday 03-06: 00:59 blocked, 01:00, 10:00 and 22:30 open.
3. Monday 10:00: reason `break` is refused and uses nothing. `need a break now` unlocks games. At 10:04 snake opens but cats stays blocked. At 10:05 snake is blocked. Unlock video at 10:10. A third unlock at 10:20 is refused. Tuesday 10:00 unlocking works again.
4. Saturday 10:00: start a 30-minute session. Snake is blocked at 10:29 and open at 10:30. Set 10:29 again and restart the browser (in Firefox, reload the extension instead): the session remains. Then empty the schedule, clear "pretend now" and start a 2-minute session: it blocks, then ends by itself (allow a short delay). The manifest lists exactly the permissions above.

## Hints

- Rule priority can express "longest wins, allow wins ties".
- Blocking page loads needs the right resource type. Redirecting to your own page also needs that page declared as web-accessible (reachable from sites).

## Extra challenge

Show a weekly list of unlocks with their reasons.
