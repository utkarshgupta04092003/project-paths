# Networking

Learn how programs talk to each other: connections, addresses, packets and the things that go wrong between two ends. You start with an echo server and finish with a small tunnel. Afterwards you can read raw bytes from a protocol, handle slow or lost data, and explain why.

## Before you start

Know one programming language well enough to use functions, loops, lists, maps and files, and how to open two terminal windows. Project 01 needs no networking knowledge and explains the basic words. Later projects use hexadecimal (base 16) bytes and tasks that run at the same time.

Everything runs on your own computer, at the loopback address `127.0.0.1`, or in a simulation. Never scan, capture or contact other people's machines. Where a project is about a protocol, use plain sockets and build the protocol yourself.

## Projects

| Project | What you'll practice | Time |
| :--- | :--- | ---: |
| [01. Echo Server and Client](01-echo-server-and-client/) | TCP connections, several clients | 5–8 hours |
| [02. Subnet Calculator](02-subnet-calculator/) | IP addresses, masks, ranges | 5–8 hours |
| [03. Local Port Checker](03-local-port-checker/) | Open, closed and silent ports | 6–9 hours |
| [04. Message Framing Lab](04-message-framing-lab/) | Byte streams, split and joined messages | 7–10 hours |
| [05. Terminal Chat Room](05-terminal-chat-room/) | Broadcasting, names, sudden leaving | 10–14 hours |
| [06. Link Quality Meter](06-link-quality-meter/) | UDP probes, loss, delay and jitter | 10–14 hours |
| [07. Raw HTTP Client](07-raw-http-client/) | Writing requests by hand, chunked replies | 11–15 hours |
| [08. Route Table Lookup](08-route-table-lookup/) | Longest prefix matching | 8–12 hours |
| [09. File Transfer over TCP](09-file-transfer-over-tcp/) | Progress, resuming, checksums | 12–16 hours |
| [10. DNS Reply Reader](10-dns-reply-reader/) | Binary packets, compressed names | 12–16 hours |
| [11. Capture File Reader](11-capture-file-reader/) | Packet headers, byte order | 12–16 hours |
| [12. Clock Sync over UDP](12-clock-sync-over-udp/) | Offset and round-trip delay | 6–9 hours |
| [13. Address Lease Server](13-address-lease-server/) | Leases, renewals, expiry | 9–13 hours |
| [14. Network Switch Simulator](14-network-switch-simulator/) | MAC tables, flooding, ARP | 9–13 hours |
| [15. Bad Network Proxy](15-bad-network-proxy/) | Delay, loss, disconnects for testing | 11–16 hours |
| [16. Home Router Simulator](16-home-router-simulator/) | Address translation, port mappings, timeouts | 10–15 hours |
| [17. WebSocket Server by Hand](17-websocket-server-by-hand/) | Handshake, frames, masking | 12–17 hours |
| [18. Publish and Subscribe Broker](18-publish-and-subscribe-broker/) | Topics, wildcards, slow subscribers | 10–15 hours |
| [19. Distance Vector Routing Simulator](19-distance-vector-routing-simulator/) | Routers sharing routes, count to infinity | 9–13 hours |
| [20. Congestion Window Simulator](20-congestion-window-simulator/) | Slow start, loss, fairness | 7–11 hours |
| [21. Local Peer File Swap](21-local-peer-file-swap/) | Pieces, hashes, several sources | 13–19 hours |
| [22. Tiny VPN-Style Tunnel](22-tiny-vpn-style-tunnel/) | Packets inside packets, size limits | 13–19 hours |

## Suggested order

Start with 01, then 02 for addresses and 04 for byte streams. If short of time, choose 01, 04 and 07.

After 01 and 04, follow any of these paths:

- Services over TCP: 03, 05, 07, 09, 17, 18, 21.
- Reading packets: 10, 11.
- Addresses and routing: 02, 08, 13, 14, 16, 19.
- Loss, delay and UDP: 06, 12, 15, 20, 22.

Do 06 before 10, which also uses UDP (single messages that may be lost).

[See all categories](../README.md)
