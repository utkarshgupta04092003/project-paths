# 21. Consumer-Driven Contract Tests

Build a tool that stops a server change from breaking the apps that use it. Each consumer (app that reads the server's replies) writes a contract: the list of things it needs.

**Time:** about 11–16 hours

Before you start, you should know HTTP, JSON with nested lists and objects, and tests.

## What to build

- Read contracts from files and call a local server.
- A wrong status code gives `status`; the body is still checked. Extra fields are ignored.
- Report `path missing`, `path null` (empty value not allowed), `path type` or `path value` (not in the allowed list).
- Optional fields may be absent, but are checked when present.
- `tags[].label` checks every list item. An empty list passes. Report a problem once per path. If a parent is missing, report only the parent.
- Print a table of every contract against every server version.
- A version may be released only if all live consumers pass.

## Sample contracts

All expect status 200 and a text `id`. Fields are required unless marked. Kiosk and mobile are live; web is not.

| Consumer | Fields |
| :--- | :--- |
| kiosk | `name` text, `price` integer, `tags` list, `tags[].label` text |
| mobile | `displayName` text, `price` integer, `state` text: `free` or `out`, `note` text, optional, may be null |
| web | `displayName` text, `stock` object, `stock.count` integer, `note` text, optional |

## Sample replies

Version P1 has status 200 and `{id:"T7", name:"Drill", price:500, state:"free", tags:[{label:"power"},{label:"heavy"}]}`.

| Version | Change from P1 |
| :--- | :--- |
| P2 | adds `displayName:"Drill"`, `note:null`, `stock:{count:2}` |
| P3 | like P2, but `state:"lost"`, second label 7, `note:5`, `stock.count:"2"` |
| P4 | like P2, but no `name` or `note`, `price:"500"`, `state:"out"`, `tags:[]` |
| P5 | like P2, but status 203 |

## Sample checker with faults

```text
check(contract, reply):
    problems = []
    for f in contract.fields:
        if a parent of f.path is in problems: continue
        v = value at f.path, using only the first item for []
        if v is absent or null:
            if f.required: add f.path + " missing"
            continue
        if not f.required: continue
        if type of v != f.type: add f.path + " type"
        else if f.allowed exists and v not in it: add f.path + " value"
    for each key in reply.body with no field: add key + " unexpected"
    return problems
canRelease(version): return check(newest contract, version) is empty
```

The newest contract is web's.

## Build and check

1. Serve the five versions and type the checker. Kiosk on P1 wrongly reports `state unexpected`.
2. Write tests from the rules and find all six faults.
3. Fix them. Problem counts for kiosk, mobile, web: P1 0,1,2; P2 0,0,1; P3 1,2,2; P4 2,1,0; P5 1,1,2.
4. Ask which versions may be released: only P2. Then make web live: none may.

## Hints

- Absent, null and a wrong type are three different things.
- Ask who is using the server today.

## Extra challenge

Build a fake server from each contract, and run a small client against it.

## Check your findings

| Case | Right | Wrong |
| :--- | ---: | ---: |
| Kiosk, P1 | pass | extra field reported |
| Kiosk, P3 label | `type` | not noticed |
| Kiosk, P4 empty tags | no label problem | label missing |
| Web, P2 `note:null` | `note null` | not noticed |
| Mobile, P3 `note:5` | `note type` | not noticed |
| Any contract, P5 | `status` | not noticed |
| Release P4, after other fixes | no | yes |
