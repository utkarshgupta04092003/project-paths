# 25. Two-Language Event Guide

Build an event guide in English and Arabic, which reads from right to left. It helps visitors of a community day use the same app in either language.

**Time:** about 8–13 hours

Before you start, you should know how to build lists and screens, store text outside your code and save a setting. You do not need to read Arabic; copy the strings given here.

## What to build

- A list of events and a detail screen with title, start time, seats left, a Save button and help line `+00 555 0142`.
- Switch language inside the app between English and Arabic, and remember it. If your toolkit must restart to change direction, do so.
- In Arabic the layout mirrors: rows and the back arrow run right to left. The phone number and `Room B2` still read left to right. Use digits 0–9 and 24-hour time in both.
- A blank Arabic title falls back to English. A blank English title shows its key, such as `[title.8]`; it never falls back to Arabic.
- Seat wording follows the plural rules below.
- Sort by start time, then ID. Saved events are remembered by ID, so switching language or restarting keeps them.

| Seats (n) | English | Arabic |
| :--- | ---: | ---: |
| 0 | No seats left | لا توجد مقاعد |
| 1 | 1 seat | مقعد واحد |
| 2 | {n} seats | مقعدان |
| n mod 100 is 3–10 | {n} seats | {n} مقاعد |
| n mod 100 is 11–99 | {n} seats | {n} مقعدًا |
| all other n | {n} seats | {n} مقعد |

Read from the top. "n mod 100" is the remainder after dividing by 100.

## Sample events

| ID | Start | English title | Arabic title | Seats |
| :--- | ---: | ---: | ---: | ---: |
| 1 | 10:00 | Choir concert | حفل الجوقة | 0 |
| 2 | 09:30 | Book market | سوق الكتب | 1 |
| 3 | 11:00 | Bread workshop | | 2 |
| 4 | 09:30 | Garden tour | جولة في الحديقة | 3 |
| 5 | 13:00 | Kite making | | 10 |
| 6 | 14:00 | Story hour | ساعة القصص | 11 |
| 7 | 15:00 | Chess open | بطولة الشطرنج | 99 |
| 8 | 16:00 | | | 100 |
| 9 | 12:00 | Map talk | محاضرة الخرائط | 102 |
| 10 | 12:00 | Film night, Room B2 | ليلة الفيلم، Room B2 | 103 |
| 11 | 17:00 | | مقهى الإصلاح | 111 |

## Build and check

1. In English the IDs are 2, 4, 1, 3, 9, 10, 5, 6, 7, 8, 11. Events 8 and 11 show `[title.8]` and `[title.11]`.
2. In Arabic the order is the same. Events 3 and 5 show English titles, 8 shows its key, and 11 shows Arabic.
3. In Arabic, check seat text by ID: 1 لا توجد مقاعد; 2 مقعد واحد; 3 مقعدان; 4, 5 and 10 use مقاعد; 6, 7 and 11 use مقعدًا; 8 and 9 use مقعد.
4. Save event 4. Switch language and restart: it is still saved and the language stays. Inspect both screens at the largest text size. The layout mirrors, nothing is cut off, and the phone number reads `+00 555 0142`.

## Hints

- Use "start" and "end" for spacing, not "left" and "right".
- Your platform may have plural and text-direction tools. Check what they produce against this table.

## Extra challenge

Add a third, made-up language with very long words, to find layouts that only fit English.
