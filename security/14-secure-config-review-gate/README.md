# 14. Secure Config Review Gate

Build a check that stops a demo service from starting with unsafe settings. It helps a team catch risky configuration before release.

**Time:** about 8–12 hours

Before you start, you should know environment variables (named values given to a program when it starts), data types and simple text patterns.

Run it only on your computer. All secret references are made up; no real secret is needed.

## What to build

- `check <environment> <file> [waivers]` accepts `dev`, `staging` or `prod`. Settings come in layers: defaults, then the file, then variables starting `APP_`. The last layer wins.
- A schema (the list of allowed settings and types) covers `tls` (encrypted connections, true/false), `debug` (true/false), `contact` (text), `dbSecret` (text), `sessionMinutes` (whole, 5–1440), `corsOrigins` (list of other websites allowed to read replies) and `logLevel` (`error`, `warn`, `info`, `debug`).
- Variable names are `APP_TLS`, `APP_DEBUG`, `APP_SESSION_MINUTES`, `APP_DB_SECRET` and so on. Booleans must be `true` or `false`.
- Staging requires `tls` true, `debug` false, and `dbSecret` shaped `secret://name/vN`, where N is a positive whole number.
- Production also requires `contact` containing `@`, `sessionMinutes` at most 60, every origin starting `https://` and not `*`, and `logLevel` not `debug`.
- Report every violation as `setting code layer`, sorted by setting. Never print a `dbSecret` value.
- A waiver (a temporary approval) names a setting, code and last valid date. Only `session-too-long` can be waived; show it as `waived`. Let tests set today's date.
- Exit (return) 0 and start the service if nothing unwaived remains; 1 for violations; 2 for an unknown environment, unknown setting or bad type.

## Sample settings

Defaults: `tls=false`, `debug=false`, `contact=""`, `dbSecret=""`, `sessionMinutes=30`, `corsOrigins=[]`, `logLevel=info`.

```text
dev:     debug=true logLevel=debug dbSecret=secret://demo-db/v1 corsOrigins=[http://localhost:3000]
staging: tls=true debug=false dbSecret=secret://demo-db/latest
prod-a:  debug=true sessionMinutes=240 logLevel=debug dbSecret=secret://demo-db/v2
         corsOrigins=[https://shop.example.test, *]
prod-b:  tls=true contact=ops@example.test dbSecret=secret://demo-db/v3
         corsOrigins=[https://shop.example.test]
```

Codes: `tls-required`, `debug-on`, `unversioned-secret`, `contact-missing`, `session-too-long`, `unsafe-origin`, `debug-logging`.

Waiver file: `sessionMinutes session-too-long 2026-06-30` and `tls tls-required 2026-06-30`.

## Build and check

1. Load layers and schema. `dev` with its file passes. `prdo` exits 2. `APP_TLSS=true` or `APP_TLS=yes` also exits 2, and the service never starts.
2. Add staging and production rules. Staging has one violation, `unversioned-secret` from the file. `prod-b` passes. `prod-a` has six: contact (default), origins (file), debug (file), log level (file), session (file) and TLS (default).
3. Test overrides on `prod-b`. `APP_SESSION_MINUTES=60` passes; 61 fails. `APP_DEBUG=true` gives `debug-on` from the variable layer. `APP_DB_SECRET=zz-raw-password` fails, and `zz-raw-password` never appears in output.
4. Use waivers. On 2026-06-30, `prod-a` shows five violations and one waived; `prod-b` with 240 minutes starts. On 2026-07-01, `prod-a` shows six and that `prod-b` run fails.

## Hints

- Store each value together with the layer that set it.
- Validate the merged result, not each file alone.

## Extra challenge

Run the gate automatically before each commit that changes a settings file.
