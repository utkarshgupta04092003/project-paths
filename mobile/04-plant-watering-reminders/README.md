# 04. Plant Watering Reminders

Build a phone app that tracks when house plants need water and reminds their owner. It helps stop plants being forgotten or watered twice.

**Time:** about 10–14 hours

Before you start, you should know how to save records, work with dates and times, ask for a system permission, and schedule a local notification (a message the phone shows without a server).

## What to build

- Add, edit and delete plants. Each has a unique name (ignoring case), a whole watering gap of 1–60 days, and a last watered date that is not in the future.
- Due date = last watered date plus the gap. Label it **Overdue**, **Due today** or **Upcoming**. Sort by due date, then name.
- **Watered** sets the last watered date to today. **Undo** reverses that plant's latest watering.
- Each plant has exactly one planned reminder: 09:00 on its due date. If that moment has passed, use the next 09:00. Recalculate after any change, and when the app is opened. Deleting a plant cancels its reminder.
- A test screen lists planned reminders and can fix the app's date and time. Send reminders to the phone only while this test clock is off. It also has **Test in 1 minute**, using the real clock.
- If notification permission is denied, keep everything else working, explain that reminders are off, and offer a way to the phone's settings. Schedule them after permission is granted.
- Plants survive closing the app.

## Sample plants

Set the test clock to 10 May 2027, 08:00.

| Name | Gap in days | Last watered |
| :--- | ---: | ---: |
| Cactus | 30 | 20 April |
| Fern | 3 | 6 May |
| Monstera | 7 | 6 May |
| Basil | 2 | 8 May |

## Build and check

1. Add the plants. The list is Fern (9 May, Overdue), Basil (10 May, Due today), Monstera (13 May) and Cactus (20 May). Reminders are Fern and Basil on 10 May, Monstera on 13 May and Cactus on 20 May, all at 09:00.
2. Water Basil. It is due 12 May and has one reminder, on that day. Set the clock to 09:30 on 10 May. Fern's reminder moves to 11 May at 09:00.
3. Undo Basil. It is due today, with its reminder on 11 May. Water Fern. The order is Basil, Fern, Monstera, Cactus, and Fern is due 13 May. Change Monstera's gap to 4. It becomes due today, with its reminder on 11 May. Delete Cactus. Exactly three reminders remain.
4. Force-close and reopen: the three plants remain. Turn the test clock off. Deny permission and check the explanation. Allow it in settings, return, press **Test in 1 minute**, and close the app. One notification arrives at about that time.

## Hints

- Give each plant's notification a fixed ID, so a new one replaces the old one.
- Calculate the planned list first. Handing it to the phone is a separate step.
- Phones may deliver a notification slightly late to save battery.

## Extra challenge

Add a **Watered** button to the notification itself.
