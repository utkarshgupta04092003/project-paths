# 06. Photo Journal

Build a phone app that keeps dated notes with photos. It helps someone remember daily moments and find them again.

**Time:** about 14–18 hours

Before you start, you should know how to use the camera or system photo picker, save files and records in app storage, handle denied permissions, and resize an image.

## What to build

- Create, edit and delete entries. Each needs one photo, a title of 1–60 characters after trimming, and a date no later than today. The note and photo description are optional.
- Take a photo or pick one. Keep your own copy, so removing the original does not damage the journal.
- List newest dates first. Within a date, put the entry created later first. Editing does not change creation order.
- Search titles and notes for the typed text, ignoring case. Show a clear message for no results.
- Show photos upright. Make each thumbnail's longest side 300 pixels, keeping its shape.
- Save an unfinished entry as one draft, through rotation and app restarts. Cancelling the camera or picker keeps the typed text. Offer **Discard**.
- If camera access is denied, explain it and keep picking available. A screen reader reads each photo's description, or its title if blank.
- A test screen shows the number of entries, saved photos (not thumbnails) and each thumbnail's size.

## Sample entries

Make three images in any drawing tool, each with a large number: image 1 is 1200 × 800 pixels, image 2 is 800 × 1200, and image 3 is 4000 × 3000. Copy them to the phone or emulator. Add entries in this order.

| Title | Date | Note | Image |
| :--- | ---: | ---: | ---: |
| Market morning | 3 July 2026 | Bought mangoes | 1 |
| Rainy walk | 5 July 2026 | Found a red umbrella | 2 |
| Desk plant | 3 July 2026 | New leaf | 3 |

## Build and check

1. Add the entries. The order is Rainy walk, Desk plant, Market morning. Counts are 3 entries and 3 photos. Thumbnail sizes are 300 × 200, 200 × 300 and 300 × 225 for images 1, 2 and 3.
2. Delete the original images, force-close and reopen. All photos still show. Searching `AN` gives Desk plant, then Market morning. `red` gives Rainy walk. `zebra` gives no results.
3. Start a new entry titled `Test`. Deny camera access, then open the picker and cancel. The title remains. Rotate, force-close and reopen: the draft remains. Discard it.
4. Change Market morning to 6 July 2026. The order is Market morning, Rainy walk, Desk plant. Delete Rainy walk. Counts are 2 and 2. Replace Desk plant's photo by taking a new one, after allowing the camera. The photo count stays 2. Turn on the screen reader and check one photo. If your simulator has no working screen reader, check the labels with the platform's accessibility inspection tool instead.

## Hints

- Save the image file first, then the record that points to it.
- Camera photos often store their rotation as extra information. Check how your tools read it.
- Decide when old or unused files are removed.

## Extra challenge

Export one entry as an image with its title and date drawn below the photo.
