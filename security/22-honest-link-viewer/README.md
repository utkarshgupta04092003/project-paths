# 22. Honest Link Viewer

Build a viewer that shows where each link in a message really goes and warns about tricks. It helps people check a link before they trust it.

**Time:** about 8–12 hours

Before you start, you should know the parts of a web address (URL), basic HTML and how to use a parsing library.

## What to build

- Read links, each with a label (the text people see) and a destination. Never open or look up a destination.
- Use a URL parser that follows the WHATWG URL Standard (the rules browsers follow). Do not split addresses by hand.
- If there is no readable absolute address, report only `unreadable`. A scheme (the part before `:`) other than `http` or `https` gets only `bad_scheme`.
- Otherwise report, in this order: `has_userinfo` (a name before `@`), `ip_host` (a number address, not a name), `encoded_name` (a host part starts with `xn--`), `not_encrypted` (`http`), `unusual_port` (not the scheme's default), `host_mismatch`.
- A label names a host if, trimmed, it has no spaces and is either a full `http`/`https` address or two or more dot-separated parts of letters, digits and hyphens ending in `test`, `example` or `com`.
- For `host_mismatch`, parse both hosts the same way, then drop one final dot and a leading `www.`. The destination must equal the label's host or end with `.` plus that host.

## Sample links

| # | Label | Destination |
| :--- | :--- | :--- |
| 1 | club.test | `https://club.test/news` |
| 2 | Read the minutes | `https://files.club.test/m.pdf` |
| 3 | CLUB.test | `https://CLUB.TEST./join` |
| 4 | club.test | `https://pay.club.test/fee` |
| 5 | pay.club.test | `https://club.test/fee` |
| 6 | www.club.test | `https://club.test/` |
| 7 | club.test | `https://other.test/club.test` |
| 8 | club.test | `https://club.test.other.test/` |
| 9 | club.test | `https://notclub.test/` |
| 10 | club.test | `https://club.test@other.test/pay` |
| 11 | club.test | `https://other.test\@club.test/` |
| 12 | club.test | `http://club.test/` |
| 13 | club.test | `https://club.test:443/` |
| 14 | club.test | `http://club.test:443/` |
| 15 | bücher.test | `https://xn--bcher-kva.test/` |
| 16 | bucher.test | `https://bücher.test/` |
| 17 | Your invoice | `http://3221225991/pay` |
| 18 | club.test | `http://[2001:db8::7]:8080/` |
| 19 | notes.pdf | `https://files.club.test/notes.pdf` |
| 20 | club.test | `javascript:alert('BOO')` |
| 21 | club.test | `/account` |
| 22 | `https://club.test/login` | `https://other.test/login` |
| 23 | (empty) | `mailto:mira@club.test` |

## Build and check

1. Parse and print hosts. Link 21 is `unreadable`; 20 and 23 are `bad_scheme`. Links 10 and 11 go to `other.test`, 16 to `xn--bcher-kva.test`, and 17 to `192.0.2.7`.
2. Add the address warnings. `has_userinfo`: 10. `ip_host`: 17, 18. `encoded_name`: 15, 16. `not_encrypted`: 12, 14, 17, 18. `unusual_port`: 14, 18.
3. Add `host_mismatch`: exactly 5, 7, 8, 9, 10, 11, 16, 18 and 22. Only 1, 2, 3, 4, 6, 13 and 19 have no warning or error.
4. Show label, real host and warnings on a local web page, with nothing clickable. Add link 24: label `<img src=x onerror=alert('BOO')>`, destination `https://club.test/`. It appears as text with no warning and no box. The browser's network panel shows no request to any destination.

## Hints

- Ending with the same letters is not the same as being a subdomain.
- Insert labels as text, never as HTML.

## Extra challenge

Warn when one label mixes alphabets, such as Latin and Cyrillic letters.
