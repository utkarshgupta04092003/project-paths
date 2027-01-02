# 02. Subnet Calculator

Build a tool that explains IP address ranges and plans a network for several teams. It helps anyone setting up an office, lab or cloud network.

**Time:** about 5–8 hours

Before you start, you should know functions, loops, sorting and binary numbers. Bit operations are explained by any language guide.

## What to build

An **IPv4 address** is 32 bits, written as four numbers from 0 to 255. In `10.20.5.77/26`, the **prefix** `/26` says that the first 26 bits name the network. The **mask** has those bits set to 1. The **network address** has all other bits 0, and the **broadcast address** (reaches everyone there) has them all 1.

- Input is four decimal parts without leading zeros or spaces, then `/0` to `/32` where a range is needed. Anything else prints `bad input`.
- `info A/P` prints network, mask, broadcast, first and last usable host, and usable count. Normally network and broadcast are not usable. For `/31` both addresses are usable, and for `/32` the one address is. Both have broadcast `none`.
- `has RANGE ADDRESS` prints `yes` or `no`. The two ends count as inside.
- `compare R1 R2` prints `same`, `first contains second`, `second contains first` or `separate`.
- `plan BLOCK FILE` gives each team its own subnet. Sort teams by host count, largest first, ties by name A–Z. Each gets the smallest subnet, never smaller than `/30`, with enough usable hosts. Place it at the lowest free address where a subnet of that size may start. If none exists, print `NAME no room` and continue.
- A row is bad if hosts is blank, not a whole number or below 1, or if an earlier good row has the same name. Print all `bad row N` lines first, then teams in placing order.

## Sample teams

Rows are numbered from 1, after the header.

```text
team,hosts
office,100
cams,6
lab,31
all,300
guest,30
audio,6
office,5
iot,
bots,0
tv,7
print,2
door,1
```

## Build and check

1. `info 10.20.5.77/26`: network `10.20.5.64`, mask `255.255.255.192`, broadcast `10.20.5.127`, hosts `.65` to `.126`, 62 usable. `info 10.1.200.9/20`: network `10.1.192.0`, broadcast `10.1.207.255`, 4094 usable.
2. `192.0.2.9/31`: network `192.0.2.8`, 2 usable (`.8`, `.9`). `203.0.113.7/32`: 1 usable. `10.9.8.7/0`: network and mask `0.0.0.0`, 4294967294 usable. `10.0.0.256/24`, `10.0.0.01/24`, `10.0.0.1/33` and `10.0.0/8` are `bad input`.
3. `has 10.20.5.64/26` gives `yes` for `10.20.5.127` and `no` for `10.20.5.128`. Compare `10.0.0.0/8` with `10.20.0.0/16`: first contains second. `10.20.0.64/26` with `10.20.0.0/24`: second contains first. `10.20.0.0/25` with `10.20.0.128/25`: separate. `10.20.0.5/24` with `10.20.0.200/24`: same.
4. `plan 10.20.0.0/24` with the teams prints `bad row 7`, `bad row 8`, `bad row 9`, then `all no room`, `office 10.20.0.0/25`, `lab 10.20.0.128/26`, `guest 10.20.0.192/27`, `tv 10.20.0.224/28`, `audio 10.20.0.240/29`, `cams 10.20.0.248/29`, `print no room`, `door no room`.

## Hints

- Turn an address into one 32-bit number first.
- Shifting a 32-bit value by 32 places surprises many languages. Test `/0`.
- A subnet of size S may only start at a multiple of S.

## Extra challenge

Given a list of ranges, merge them into the fewest ranges that cover exactly the same addresses.
