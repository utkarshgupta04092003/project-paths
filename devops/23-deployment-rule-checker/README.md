# 23. Deployment Rule Checker

Build a gate that reads deployment manifests (files describing how to run a service) and blocks unsafe ones. It helps a team catch mistakes before they reach a running system.

**Time:** about 9–13 hours

Before you start, you should know how to read JSON and write command-line programs that return an exit code (a number showing success or failure).

## What to build

- `check --today DATE` reads all manifests and waivers, and lists violations sorted by service, then environment, then rule.
- Rules: **R1** `memory` (MiB) is present and from 1 to 512. **R2** the image has a digest (`@sha256:` and more) or a tag (after `:` in the part after the last `/`) that is not `latest`. **R3** `user` is present and not 0. **R4** `privileged` (full access to the host) is not true. **R5** in `prod`, `replicas` (copies, default 1) is at least 2. **R6** a variable whose name contains `PASSWORD`, `TOKEN` or `SECRET`, in any case, uses `from_secret`, not text. **R7** two services in one environment do not share a port; report both.
- A waiver excuses one service, environment and rule, up to and including its `until` date. R4 cannot be waived.
- Also report waivers that are `expired` (past date, violation still there), `not allowed` (R4) or `unused` (nothing to excuse).
- Bad JSON, a missing `name`, `env` or `image`, a wrong type, or a repeated name in one environment is invalid input: exit 2 and check no rules. Violations give exit 1, otherwise 0.
- `deploy ENV --today DATE` copies that environment's manifests to `live/ENV` only if it has no unwaived violations.

## Sample manifests

Save each line as its own file.

```text
{"name":"cart","env":"prod","image":"shop/cart:1.4","memory":512,"user":1000,"replicas":2,"ports":[8001]}
{"name":"web","env":"prod","image":"shop/web:latest","memory":256,"user":1000,"replicas":2,"ports":[8002]}
{"name":"mail","env":"prod","image":"localhost:5000/mail","memory":128,"user":1000,"replicas":2}
{"name":"search","env":"prod","image":"shop/search@sha256:9c1f","memory":513,"user":1000,"replicas":2}
{"name":"pay","env":"prod","image":"shop/pay:2.0","memory":256,"user":1000,"replicas":1,"vars":{"API_TOKEN":{"from_secret":"pay"}}}
{"name":"auth","env":"prod","image":"shop/auth:3.1","memory":256,"user":0,"replicas":2,"vars":{"db_password":"abc"}}
{"name":"report","env":"prod","image":"shop/report:1.0","memory":256,"replicas":2,"ports":[8001]}
{"name":"stock","env":"prod","image":"shop/stock:1.0","memory":128,"user":1000}
{"name":"help","env":"prod","image":"shop/help:1.0","memory":1,"user":1000,"replicas":2,"vars":{"COLOUR":"blue"}}
{"name":"cart","env":"dev","image":"shop/cart:1.5","memory":512,"user":1000,"ports":[8001]}
{"name":"debug","env":"dev","image":"shop/debug:0.1","memory":256,"user":1000,"privileged":true}
{"name":"jobs","env":"dev","image":"shop/jobs:0.9","user":1000,"vars":{"SECRET_KEY":""}}
```

| Waiver (service, env, rule) | Until |
| :--- | ---: |
| pay, prod, R5 | 2027-03-10 |
| stock, prod, R5 | 2027-03-09 |
| debug, dev, R4 | 2027-12-31 |
| web, dev, R2 | 2027-12-31 |
| report, prod, R3 | 2027-04-01 |

## Build and check

1. With no waivers, there are 13 violations and exit 1. Only dev `cart` and `help` are clean. `auth` breaks R3 and R6; `report` breaks R3 and R7; prod `cart` breaks only R7.
2. With waivers on `2027-03-10`: 11 violations remain, `pay` and `report` R3 are waived, `stock` is expired, `debug` is not allowed and `web` is unused. On `2027-03-11`, 12 remain.
3. `deploy dev` fails and creates nothing. Set `debug` to not privileged, give `jobs` memory 256 and use `from_secret` for its key. `deploy dev` now copies 3 files, although `deploy prod` still fails.
4. Change `help` memory to `"1"`: exit 2. Restore it and add a second prod `help` file: exit 2. Neither run changes `live`.

## Hints

- Keep each rule separate from the code that applies waivers.
- One rule needs to see more than one manifest.

## Extra challenge

Run the check automatically before each commit, using a Git hook.
