# 13. Address Lease Server

Build a server that lends IP addresses to devices for a limited time, like the DHCP service on a home router. No two devices may hold the same address.

**Time:** about 9–13 hours

Before you start, you should know dictionaries, saving a file safely, and what an IP address is.

## What to build

- The pool is `10.0.0.10`–`.13`. `.13` is reserved for device R. Messages are simple text, not real DHCP. A test clock counts seconds.
- `DISCOVER dev` replies `OFFER ip` or `NONE`. R gets `.13`. Others get, in this order: the address they now hold or are offered; their previous leased address if free; the lowest free address never leased; the free address whose last lease ended longest ago.
- An offer lasts 10 s. Repeating `DISCOVER` repeats it and restarts the 10 s.
- `REQUEST dev ip` replies `ACK` if that address is offered to or leased by that device, otherwise `NAK`. `ACK` starts a 100 s lease.
- `RENEW dev` restarts an active lease for 100 s (`ACK`), otherwise `NAK`. `RELEASE dev` frees it.
- `DECLINE dev ip` means the device found the address already in use. If it is offered or leased to that device, block it for 600 s.
- An offer, lease or block ending at time `e` is over when the clock is `e` or later. Handle endings before each message.
- Leases, blocks and address history survive a restart. Offers do not.

## Sample script

Numbers are the time in seconds, and `.10` means `10.0.0.10`. Run the left column, then the middle, then the right.

```text
0 DISCOVER A         23 DISCOVER R        124 RENEW R
0 DISCOVER A         24 REQUEST R .13     130 DISCOVER R
0 DISCOVER B         50 RENEW A           130 DISCOVER F
1 REQUEST A .10      60 RELEASE B         149 RENEW A
2 REQUEST B .10      61 DISCOVER D        (restart at 150)
10 REQUEST B .11     62 REQUEST D .11     151 DISCOVER H
11 DISCOVER B        63 DISCOVER B        162 DISCOVER B
12 REQUEST B .11     70 DECLINE A .10     230 DISCOVER F
20 DISCOVER C        71 DISCOVER A        669 DISCOVER G
21 REQUEST C .12     121 DISCOVER E       670 DISCOVER A
22 DISCOVER D        121 RENEW C
                     122 REQUEST E .12
```

## Build and check

1. Build offers and requests. Up to time 12, A is offered `.10` twice and B `.11`. A gets `ACK`. B gets `NAK` at 2 and at 10 (its offer just ended), then is offered `.11` again and gets `ACK`.
2. Add renewal, release and blocking. C gets `.12`. D gets `NONE` at 22. R gets `.13` and `ACK`. `RENEW A` is `ACK`. D is then offered `.11` and gets `ACK`. B gets `NONE` at 63, and A at 71.
3. Add expiry. At 121, E is offered `.12` and C gets `NAK`. E gets `ACK`. At 124, R gets `NAK`. At 130, R is offered `.13` and F gets `NONE`. At 149, A gets `NAK`.
4. Add saving and restart. H gets `NONE`. At 162, B is offered `.11`, its old address. At 230, F is offered `.11`, free longer than `.12`. At 669, G is offered `.11`. At 670, A is offered `.10`.

## Hints

- Write one function that ends everything that is due, and call it first.
- Keep "who has it now" apart from "who had it before".

## Extra challenge

Serve the messages over UDP on 127.0.0.1 and make the client renew halfway through each lease.
