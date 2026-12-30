# 18. Photo Worksheet Reader

Build a tool that reads the name, date, and score from worksheet images and asks a person about anything unclear. It helps a teacher record results without trusting guesses.

**Time:** about 7–10 hours

Before you start, you should know how to send an image to a language model, check dates and number ranges, and keep a saved record. Use any local or hosted model that reads images.

## What to build

- Accept JPEG or PNG files. Reject unreadable files without calling the model.
- Ask for `name`, `date`, and `score`, each with `status` (`read`, `unclear`, or `not_found`) and `value`. The value is null unless the status is `read`.
- A read name is not blank, a date is a real `YYYY-MM-DD` date, and a score is a whole number from 0 to 20. Retry a bad reply once, then offer manual entry.
- Show the image beside the fields. A person confirms, corrects, or marks each one unknown. A record is done only when all three are settled.
- Keep the model's first value separately from the person's choice.
- If all three are `not_found`, say the expected fields could not be found. Save no record.
- Keep records after a restart. Uploading the same file again opens its record.

## Sample images

Make 1000 × 700 images with black text about 48 pixels high on white. Use a drawing program, or print and photograph them.

Each worksheet has three lines: `Student name:`, `Date:`, and `Score:`, filled in as below.

| File | Student name | Date | Score |
| :--- | ---: | ---: | ---: |
| `w1.png` | Tavi Olund | 2026-04-14 | 17 / 20 |
| `w2.png` | Ren Mbatha | 2026-04-15 | 12 / 20 |

In `w2.png`, blur the 12 until you cannot read it. Make `w3.png` with one large blue circle and no text. For `bad.png`, put `hello` in a text file and rename it.

## Build and check

1. Upload `w1.png`. Expect Tavi Olund, 2026-04-14, and 17. Confirm all three and check that the record is done.
2. Upload `w2.png`. Expect the name and date, with the score `unclear`. If the model reads a number, blur more. Confirm two fields, then mark score unknown: the record is done. Change unknown to 12; the first value stays null.
3. Upload `w3.png` and expect the "could not be found" message and no record. Upload `bad.png` and expect an error with no model call. Restart and check that two records remain.
4. Feed your validator three made-up replies: a score of 25, a date of `2026-02-30`, and status `unclear` with value 12. Check that all are rejected.

## Hints

- A valid value can still be wrong. That is why a person compares it with the image.
- Recognise a repeated upload from the file's contents, not its name.

## Extra challenge

Test ten images of your own and report, for each field, how often people had to correct the model.
