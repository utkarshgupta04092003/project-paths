# 20. Delegated Calendar Access

Build an app that reads a user's calendar with their permission, without learning their password. It helps people share only the access a tool needs.

**Time:** about 14–19 hours

Before you start, you should know HTTP APIs, browser redirects and sessions, and be able to install a local server.

Run an established identity provider (a sign-in server) on your computer, with made-up users. Choose one that issues signed JWT access tokens and supports both revocation (cancelling) and introspection (asking if a token is still active) of those tokens. Keycloak is one free choice. Use vetted OpenID Connect (a standard sign-in and permission protocol) libraries. Never write your own token or cryptography code.

## What to build

- Three parts: the provider, a calendar API and a client app. The client uses the authorization code flow with PKCE (a browser sign-in that protects the returned code).
- The access token (a temporary pass for the API) lasts 10 minutes. Both clients request `openid`, which sign-in needs. The only calendar permission the main client may request is `calendar.read`. A separate test editor client may also get `calendar.write`.
- `GET /events` returns your events, ordered by start then ID; optional `from` is included and `to` is excluded. `GET /events/{id}` returns one. `POST /events` returns `201`.
- The API checks signature, issuer (who made the token), audience (which API it is for), expiry and scope (allowed action). Bad or expired tokens get `401`; missing scope gets `403`; another user's event gets `404`.
- The API also asks the provider whether the token is still active (introspection). It may reuse a "yes" while it is less than 60 seconds old.
- A token is expired from its expiry time onward, with no extra allowance (turn off any library "clock tolerance").
- Events survive restart. In test mode, you can fix the API's clock at a chosen time.

## Sample events (all 2026, UTC)

| ID | Owner | Start | Title |
| :--- | ---: | ---: | ---: |
| 1 | ari | 05-04 10:00 | Open studio |
| 2 | ari | 05-02 18:00 | Glaze class |
| 3 | bo | 05-01 09:00 | Kiln repair |
| 4 | ari | 05-04 10:00 | Clay delivery |
| 5 | bo | 05-03 14:00 | Board meeting |
| 6 | ari | 06-01 09:00 | Summer fair |
| 7 | ari | 04-30 17:00 | Stock count |
| 8 | bo | 05-02 18:00 | Open studio |
| 9 | ari | 05-10 11:00 | Kids session |
| 10 | bo | 05-12 08:00 | Van service |

## Build and check

1. Sign in as Ari: the client shows IDs 7, 2, 1, 4, 9, 6. In a separate browser session, Bo sees 3, 8, 5, 10.
2. Send direct requests with Ari's read token. May 1 to June 1 gives 2, 1, 4, 9. Event 3 gets `404`; POST gets `403` and ten events remain. No token or a changed token gets `401`. The editor client, signed in as Ari, can POST (`201`).
3. Restart the API. Set its clock to now (time T) and read: `200`. Send Ari's read access token to the provider's revocation endpoint, signed in as the client that received it. At T+59 seconds it still reads; at T+60 it gets `401`. Bo still reads.
4. Sign Ari in again. Note the token's expiry E. Restart the API. At E−1 second, read: `200`. At E: `401`, even though the cached "yes" is one second old.

Do steps 3 and 4 within the token's real lifetime, because the provider keeps its own clock.

## Hints

- Check that revoking in your provider really makes introspection answer "not active".
- Use the user ID from the verified token, never one sent in the request.

## Extra challenge

Let Ari let Bo view one event, then withdraw that permission.
