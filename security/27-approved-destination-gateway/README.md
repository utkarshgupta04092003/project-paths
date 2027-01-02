# 27. Approved Destination Gateway

Build a service that sends messages to partner systems but can be tricked into reaching nothing else. It helps prevent server-side request forgery, where a caller uses your server to reach private machines.

**Time:** about 10–15 hours

Before you start, you should know HTTP clients and servers, IP addresses, address ranges such as `10.0.0.0/8`, and timeouts.

## What to build

- `POST /dispatch` takes exactly `id` and `message` (1–100 characters). Callers never give an address. Anything else is `bad_request`.
- A settings file lists destinations (ID, host, path, enabled). IDs are case-sensitive. Check in order: request shape, `unknown_id`, `disabled`.
- Look up the host with a fake resolver (name-to-address table). No address is `no_address`. If any returned address is blocked, report `blocked_address`.
- Blocked: `0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16`, `224.0.0.0/4`, `240.0.0.0/4`, `::`, `::1`, `fc00::/7`, `fe80::/10`, `ff00::/8`. Treat `::ffff:a.b.c.d` as `a.b.c.d`. Use a library to parse addresses.
- Connect to the checked address, without a second lookup. A fake connector maps it to a stand-in server on your computer. Record every connection.
- Never follow a redirect (`redirect_refused`). Wait at most 2 seconds (`timeout`). Read at most 1,024 reply bytes (`too_large`). Other non-success status is `remote_error`; success is `sent`.
- Never pass on the caller's headers.

The example ranges `192.0.2.0/24` and `198.51.100.0/24` stand for public addresses here.

## Sample destinations

Each host is the ID plus `.partner.test`, with path `/hook`. Replies are `200` unless shown.

| ID | Resolves to | Note |
| :--- | ---: | ---: |
| pay | `192.0.2.10` | |
| mail | `198.51.100.7` | |
| old | `192.0.2.11` | disabled |
| multi | `192.0.2.20`, `10.0.0.5` | |
| meta | `169.254.169.254` | |
| self | `127.0.0.1` | |
| mapped | `::ffff:127.0.0.1` | |
| gone | nothing | |
| hop | `192.0.2.30` | `302` to your local admin page |
| slow | `192.0.2.31` | replies after 5 seconds |
| big | `192.0.2.32` | 2,000 bytes |
| down | `192.0.2.33` | `500` |
| above | `172.32.0.1` | |
| below | `172.31.255.255` | |
| flip | `192.0.2.40`, then `127.0.0.1` | changes after one lookup |

Also run a local "admin page" that counts visits.

## Build and check

1. Dispatch `pay` and `mail`: both `sent`. `old` is `disabled`; `nope` and `PAY` are `unknown_id`. A request with an extra `url` field is `bad_request`. There are two connections.
2. Add address checks. `multi`, `meta`, `self`, `mapped` and `below` are `blocked_address`; `gone` is `no_address`; `above` is `sent`.
3. Add reply limits. `hop`, `slow`, `big`, `down` give `redirect_refused`, `timeout`, `too_large`, `remote_error`.
4. Dispatch `flip` twice: `sent` to `192.0.2.40`, then `blocked_address`. Across these 19 dispatches there are exactly 8 connections, and the admin counter is 0. Send the caller's `Authorization` header with `pay`: the stand-in never receives it.

## Hints

- Check your HTTP client's redirect and proxy defaults.
- If the client looks up the name again, your check may not cover the address it uses.

## Extra challenge

Use HTTPS stand-ins with a test certificate. Connect to the checked address while still verifying the host name.
