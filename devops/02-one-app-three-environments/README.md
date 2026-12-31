# 02. One App, Three Environments

Run the same app as development, staging (a practice copy of the real setup) and production (the real one). It helps a team change settings without changing code.

**Time:** about 5–8 hours

Before you start, you should know how to build a small web API and read environment variables (named values given to a program when it starts).

## What to build

- `APP_ENV` must be `development`, `staging` or `production`. It selects one settings file. A shared file holds defaults.
- For each setting, an environment variable beats the environment's file, which beats the shared file. An empty value is still a value: it is invalid and does not fall back.
- `PORT` is a whole number from 1024 to 65535. `MAX_ITEMS` is a whole number from 1 to 100. `GREETING` is not empty. Staging and production need `API_TOKEN` of at least 12 characters.
- Check all settings at startup. If any are bad, name every bad one, exit with a failure code, and do not listen. Never print the token.
- `GET /config` returns `env`, `port`, `greeting`, `maxItems` and `tokenSet` (true or false). `GET /greet` returns the greeting.
- `POST /items` with `{"name":"a"}` returns 201. An empty name returns 400. A full list returns 409. `GET /items` lists items, kept in memory.
- `DELETE /items` empties the list and returns 204. Outside development it needs header `X-Token` equal to the token, or it returns 401.

## Sample settings

| File | Contents |
| :--- | :--- |
| `shared.env` | `GREETING=Hello`, `MAX_ITEMS=5` |
| `development.env` | `PORT=3001`, `GREETING=Hi from dev` |
| `staging.env` | `PORT=3002`, `MAX_ITEMS=3` |
| `production.env` | `PORT=3003`, `GREETING=Welcome`, `MAX_ITEMS=10` |

Give tokens only as environment variables: `staging-token-123` for staging and `prod-token-4567` for production. Set none for development.

## Build and check

1. Start all three at once. `/config` shows: development 3001, `Hi from dev`, 5, false. Staging 3002, `Hello`, 3, true. Production 3003, `Welcome`, 10, true.
2. In staging, add `a`, `b` and `c`, each 201. Adding `d` gives 409. Adding `d` in development gives 201. Delete in staging with no token, then with the production token: both 401, and three items remain. The staging token gives 204. Delete in development with no token: 204.
3. Restart staging with `MAX_ITEMS=1` as an environment variable. `/config` shows 1. The first item is accepted and the second gets 409. Stop it. Add the line `GREETING=` to `staging.env` and start it: startup fails and names `GREETING`. Remove the line.
4. Stop production. Start it with no token and `MAX_ITEMS=abc`: both names are reported and port 3003 refuses connections. Token `short` fails too. `APP_ENV=qa` fails and names `APP_ENV`. Search your project files and saved output for `prod-token-4567`: there are no matches.

## Hints

- Load and check everything in one place, then pass the result to the rest of the app.
- "Missing" and "empty" are different. Test which one your language gives you.

## Extra challenge

Add a command that prints which source supplied each setting, with the token hidden.
