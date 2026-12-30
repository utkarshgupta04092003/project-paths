# 52. Offline Language Phrasebook

Build a phrasebook that helps a traveller find a phrase and hear it spoken, even with no internet connection.

**Time:** about 18–28 hours

Before you start, you should know how to load files from a web address, save data in the browser, and use a service worker (a script that can answer page requests while offline).

## What to build

- Show phrases in ID order with their English text, Lumi text (a made-up language) and topic.
- Search both languages as you type. Ignore letter case and spaces at either end. A blank search shows everything. With no match, show “No phrases found”.
- Add a “Save for offline” button. It saves the page, the phrase list and every recording it can get. One failed recording must not stop the others.
- Mark a phrase “Ready offline” only when its text and recording are both saved. Show the total, such as “3 of 4 ready”.
- When a recording is unavailable, keep the text visible and say “Audio not saved”.
- Pressing Save again retries missing items without making duplicates. A “Remove saved audio” button clears every saved recording and mark.
- After a reload, work out the marks from what is really saved, not from an old flag.
- Support keyboard use. At 360 pixels wide, nothing scrolls sideways.

## Sample phrases

| ID | English | Lumi | Topic | Recording |
| :--- | ---: | ---: | ---: | ---: |
| p1 | Where is the station? | Sora te vanu? | Travel | `p1` |
| p2 | How much is the ticket? | Miko ta belu? | Travel | `p2` |
| p3 | A table for two, please. | Dun pali, sefa. | Food | `p3` |
| p4 | I need water. | Nami oru. | Food | `p4` |

Record yourself reading each Lumi phrase, 1–3 seconds each, in any audio format your browser plays. Put the files beside your page and serve them from your own computer. At first, leave the `p4` file out on purpose.

## Build and check

1. Show all four phrases, marked not ready, with “0 of 4 ready”. Search `TA`: expect p1, p2 and p3. Search `sefa`: only p3. Search `zebra`: check the empty message.
2. Press Save. p1–p3 should be ready and p4 should say “Audio not saved”, with “3 of 4 ready”. Turn on offline mode in the browser's developer tools and reload. All four texts should appear, and p1–p3 should play.
3. While offline, press play on p4. Its text stays and the missing audio is explained. Add the `p4` file, go online, and press Save twice. Expect four phrases, not eight, and “4 of 4 ready”. Go offline, reload, and play p4.
4. Delete the saved p2 recording with the developer tools and reload, still offline. Expect “3 of 4 ready”, with p2 not ready. Go online and press “Remove saved audio”. Expect “0 of 4 ready”. Save again, then repeat one search and playback using only the keyboard at 360 pixels wide.

## Hints

- A “not found” reply is still a reply. Check it before saving anything.
- Test offline with a full reload, not only by clicking around.

## Extra challenge

Let users download only the topics they choose, and show how much space each topic uses.
