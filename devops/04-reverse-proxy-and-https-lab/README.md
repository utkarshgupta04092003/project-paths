# 04. Reverse Proxy and HTTPS Lab

Put a reverse proxy (a server that receives requests and passes them to apps behind it) in front of two apps, with encrypted HTTPS. It shows how one front door can serve several sites.

**Time:** about 8–12 hours

Before you start, you should know what ports, host names and request headers are, and how to run two programs at once.

## What to build

- Run two copies of the sample app, named `shop` and `blog`, listening only on your own computer (`127.0.0.1`). Use any proxy server.
- Make your own certificate authority (a signer your tools can choose to trust). Use it to sign one certificate for `shop.localhost`, `blog.localhost` and `spare.localhost`.
- HTTPS on port 8443 sends `shop` and `blog` names to their apps. `spare.localhost` returns 404.
- HTTP on port 8080 returns 308 (moved permanently) to the same host, path and query on HTTPS port 8443.
- The proxy passes on the original `Host` header. It sets `X-Forwarded-Proto: https` and `X-Forwarded-For` (the caller's address), replacing anything the caller sent.
- If an app is down, its host returns 502. The other site keeps working.
- Reject request bodies over 1,048,576 bytes with 413.

## Sample app

| Request | Reply |
| :--- | :--- |
| `GET /whoami` | 200, JSON with `app`, and the `host`, `proto` and `client` it received in headers (empty if absent) |
| `POST /upload` | 200, `{"bytes": n}` for the body size |

Point the three names to `127.0.0.1` in your hosts file, or use your request tool's option to do so. Make two files of zero characters: 1,000,000 bytes and 2,000,000 bytes. Keep private keys out of version control. Give your client the authority's certificate file rather than installing it system-wide.

## Build and check

1. Start both apps and call each directly. `app` is `shop` or `blog`, and `proto` is empty.
2. Make the certificates and enable HTTPS. Without the authority file, your client reports a certificate error. With it, and no option that skips trust or name checks, both sites return their own `app`. (Windows' built-in `curl` also needs `--ssl-revoke-best-effort`, because your authority publishes no revocation list.) `proto` is `https`, `host` starts with the site name, and `client` is your own local address (`127.0.0.1` or `::1`).
3. Request `http://shop.localhost:8080/whoami?x=1`. Get 308 with `Location: https://shop.localhost:8443/whoami?x=1`. Over HTTPS, send your own `X-Forwarded-For: 9.9.9.9` and `X-Forwarded-Proto: http`. The app shows neither value.
4. Stop `blog`. It gives 502 while `shop` gives 200. Restart only `blog`: it gives 200. `spare` gives 404. Upload the small file to `shop` and read 1000000 bytes. The large file gets 413. Request `https://127.0.0.1:8443` with the authority file: the client rejects the name.

## Hints

- Modern clients match names against the certificate's alternative names list.
- Read the proxy's error log after every failure.
- Some headers are added to by default rather than replaced.

## Extra challenge

Swap in a new certificate and reload the proxy while requests keep running.
