# 35. Sample Form Review Inbox

Build an inbox that reads made-up event forms from images and sends doubtful fields to a person. It helps organizers correct mistakes before counting seats.

**Time:** about 9–12 hours

Before you start, you should know how to load image files, ask a model that can read images for named fields, and save records. A local or hosted image model, or a text-reading tool followed by a language model, is fine.

## What to build

- For each form, ask for `name`, `event_date` (year-month-day), `seats`, and `meal` (`vegetarian` or `none`). Each field has a `value` and a `status`: `read`, `unclear` (something is there but unreadable), or `missing` (blank).
- Reject a reply unless all four fields exist, `read` has a value, and other statuses have null.
- Code marks a read value `invalid` if it is not a real date, seats are not a whole number from 1 to 4, or the meal is not allowed.
- A form is `accepted` when all fields are valid reads. Otherwise it is `needs_review`. An unreadable file or a reply that fails twice makes it `failed`, and other forms continue.
- A reviewer sees the image and enters values under the same rules. Keep the model's reading and the accepted value separately.
- Keep records after restart. Uploading identical file content again changes nothing.

## Sample forms

Make four PNG images, 800 × 600 pixels, with large typed labels and values.

| File | Name | Date | Seats | Meal |
| :--- | ---: | ---: | ---: | ---: |
| F1.png | Mira Solis | 2027-03-14 | 2 | vegetarian |
| F2.png | Tomas Reed | 2027-03-21 | 1 | none |
| F3.png | (blank) | 2027-03-14 | 4 | none |
| F4.png | Lena Park | 2027-03-14 | 6 | vegetarian |

On F2, cover the two day digits with a solid black box. For F5.png, save the word `broken` in a text file and rename it.

## Build and check

1. Load all five. Expect 1 accepted (F1), 3 needs review, and 1 failed (F5). F2's date is `unclear`, F3's name is `missing`, and F4's seats are `invalid`.
2. As reviewer, enter 2027-03-21 for F2. Expect 2 accepted, 2 needs review, 1 failed. F2 keeps its image, the `unclear` reading, and your value.
3. Restart and upload F2 again. Counts and your value stay the same. Try entering 6 seats for F4: it is rejected. F3's name stays empty because the form does not give one.
4. Feed your validator a made-up reply with name "Sam" and status `missing`: it is rejected. Then feed one with a `read` date of 2027-02-30: the date is marked `invalid`.

## Hints

- A rejected reply and an invalid value are different problems. Handle them separately.
- Identify a file by its content, not only its name.

## Extra challenge

Photograph printed copies at an angle and compare how many fields need correction.
