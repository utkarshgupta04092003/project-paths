# 14. Notification Preference Router

Build an API that decides where each message goes, based on each user's choices. It helps a community centre reach members without bothering them.

**Time:** about 8–11 hours

Before you start, you should know how to build a JSON API, save related records together, and handle a request that is sent twice.

## What to build

- The channels are `email` and `inapp`. The topic `announcements` is optional and may be muted. The topic `security` is required and may not. Delivery is fake: only save a record.
- `GET /users/{userId}/preferences` returns `200` with `channels` (enabled) and `mutedTopics`. `PUT` on the same path replaces both and returns `200`. Unknown users return `404`. Unknown values, repeated values or muting `security` return `400`.
- `POST /messages` takes `messageId`, `topic`, `channels` and `text`. Return `201` with one decision for every user and requested channel, ordered by user ID, then `email` before `inapp`.
- A decision is `sent` or `skipped`. A skip has a `reason`: `topic_muted` if the topic is muted, otherwise `channel_off` if the channel is not enabled.
- Return `400` for blank `messageId` or `text`, an unknown topic, or a channel list that is empty, repeated or unknown.
- Repeating a `messageId` with the same topic, channels and text returns `200` with the first decisions, even if preferences have changed. Different content returns `409`. Neither creates deliveries, even when copies arrive together.
- `GET /users/{userId}/deliveries` returns `200` with that user's `sent` records, oldest first, or `404`.
- Keep everything after a restart.

## Sample data

| User | Enabled channel | Muted topics |
| :--- | ---: | ---: |
| asha | `email` | none |
| dev | `inapp` | none |

| Message ID | Topic | Channels | Text |
| :--- | ---: | ---: | ---: |
| m1 | `announcements` | `email`, `inapp` | Hall closes early |
| m2 | `announcements` | `email`, `inapp` | Craft fair Saturday |
| m3 | `security` | `email`, `inapp` | Please change your demo password |
| m4 | `announcements` | `email` | New chairs arrived |
| m5 | `security` | `email` | Demo sign-in notice |

## Build and check

1. Route by channel. Send m1. Asha gets `email`; Dev gets `inapp`. The other two decisions are `skipped` with `channel_off`.
2. Mute a topic. Add `announcements` to Asha's muted topics and send m2. Both of Asha's decisions say `topic_muted`. Dev's match step 1.
3. Required and repeated. Muting `security` returns `400`. Send m3: Asha gets `email`, Dev gets `inapp`. Send m4: Asha is `topic_muted` and Dev is `channel_off`. Send m1 again and get `200` showing Asha's email as `sent`. Send m1 with new text and get `409`.
4. Restart and repeat. Asha still has `announcements` muted. Send m5 10 times at once. One reply is `201` and nine are `200`. Asha now has three deliveries (m1, m3, m5). Dev also has three (m1, m2, m3).

## Hints

- Keep "which topics" separate from "which channels".
- Save the message and its decisions as one change.

## Extra challenge

Add a daily digest choice that collects optional messages into one fake delivery.
