# 18. Publish and Subscribe Broker

Build a server that passes messages from publishers to everyone who subscribed to a matching topic (a named channel). Sensors and apps use this to share updates without knowing each other.

**Time:** about 10–15 hours

Before you start, you should know TCP sockets, reading lines from a stream, serving several clients at once and queues.

## What to build

- Lines are `SUB pattern`, `UNSUB pattern`, `PUB topic message`, `PUB -r topic message`, `PAUSE` and `RESUME`. The message is the rest of the line.
- A topic has levels split by `/`, none empty, without `+` or `#`. In a pattern, `+` matches exactly one level. `#`, allowed only last, matches any number of remaining levels, including none. A wildcard fills a whole level. Errors reply `ERR bad-topic` or `ERR bad-pattern`.
- `PUB` replies `OK n`, the number of clients it goes to. Each gets one `MSG topic message`, even if several of its patterns match.
- `-r` also stores the message as the topic's latest. A new `SUB` replies `OK`, then sends matching stored messages sorted by topic. `-r` with no message deletes the stored one, sends nothing and replies `OK 0`.
- `PAUSE` holds a client's `MSG` lines in a queue of 3. A new one pushes out the oldest. `RESUME` replies `OK`, then sends `DROPPED k` if any were lost, then the queue. Paused clients still count in `n`.
- `UNSUB` and `PAUSE`/`RESUME` reply `OK`. Disconnecting removes subscriptions, not stored messages. A client that stops reading must not delay others.

## Sample session

Clients A–E stay connected. P publishes. Wait for each reply before the next line.

```text
1  A SUB home/+/temp          11 P PUB home//temp 1
2  B SUB home/#               12 A SUB home/#/temp
3  B SUB home/kitchen/temp    13 A SUB home/ki+/temp
4  C SUB +/+/temp             14 P PUB -r home/hall/temp 18
5  P PUB home/kitchen/temp 21 15 P PUB -r home/bed/temp 17
6  P PUB home/temp 19         16 P PUB -r home/hall/temp 20
7  P PUB home 1               17 D SUB home/+/temp
8  P PUB office/desk/temp 22  18 P PUB -r home/bed/temp
9  P PUB home/kitchen/temp/max 30
10 P PUB homework/x 1         19 E SUB home/#
```

## Build and check

1. Match patterns. Lines 5–10 reply `OK` 3, 1, 1, 1, 1 and 0. B receives 4 messages, A 1 and C 2.
2. Validate and store. Line 11 is `bad-topic`; 12 and 13 are `bad-pattern`. Lines 14–16 each reply `OK 3`. D receives bed 17, then hall 20. Line 18 replies `OK 0`. E receives only hall 20.
3. Send `A PAUSE`, then publish values 1 to 5 to `home/a/temp`. Each replies `OK 5`. `A RESUME` gives `DROPPED 2`, then values 3, 4 and 5.
4. Unsubscribe B from `home/#`, then publish to `home/kitchen/temp`: `OK 5`. Unsubscribe B from the kitchen topic and publish again: `OK 4`. Disconnect A and publish: `OK 3`. Finally, let one subscriber stop reading and publish 10,000 messages of 1 KiB. Each `OK` must still arrive within 1 s.

## Hints

- Match level by level, not with text prefixes.
- Give each client its own outgoing queue and writer, so publishing never waits for a socket.

## Extra challenge

Add `PUB` with acknowledgement: resend until the subscriber confirms, and make repeats recognisable.
