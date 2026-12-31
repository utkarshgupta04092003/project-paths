# 07. Safe File Upload Desk

Build a file desk with unsafe uploads, then protect it. It lets members of a small group store files without harming the app or each other.

**Time:** about 12–17 hours

Before you start, you should know sessions, multipart uploads (forms that send files), file paths and HTTP response headers.

Test only your own app on your computer, inside an empty lab folder.

## What to build

- Test users mira and dev sign in. `POST /files` takes `name` and `file`; success returns `201` with an ID.
- Names are 1–50 letters, digits, spaces, dots, hyphens or underscores, and cannot start with a dot. Invalid names and empty files get `400`; files over 2,048 bytes get `413`.
- Allow `.png` with the PNG signature `89 50 4E 47 0D 0A 1A 0A` (first bytes in hexadecimal), and `.txt` containing only printable ASCII, tabs and line breaks. Ignore extension case. Others get `415`.
- Allow three files per user, then `409`, even with simultaneous uploads.
- Check sign-in, name, size, type, then quota.
- Store files under random names outside any public folder. `GET /files/{id}` lets only the owner download (`200`). Others get `404`; signed out gets `401`.
- Downloads use the checked content type, `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`.
- Files and records survive restart.

## Sample files and weak code

Make `hello.txt` containing `Hello from Mira.`, `dev.txt` containing `Hello from Dev.`, and `boo.html` containing `<script>alert('BOO')</script>`. Make `fake.png` containing `not a picture`, a real 1×1 `dot.png` under 2,048 bytes, an empty `empty.txt`, and files of 2,048 and 2,049 letter `a`s named `edge.txt` and `big.txt`.

```text
upload(name, file): save bytes to "lab/public/uploads/" + name; return 201
serve lab/public/ as ordinary static files
```

## Build and check

1. Build the weak app. Upload and open `/uploads/boo.html`: it shows `BOO`. Upload hello.txt with name `../escaped.txt`: it lands in `lab/public/`. Upload hello.txt under its own name as mira. Then upload dev.txt as dev with name `hello.txt`: mira's content is replaced.
2. Clear data. Add validation. As mira, `boo.html` and `fake.png` get `415`, the escaping name `400`, empty `400`, and big `413`. Nothing is saved.
3. Add safe storage and downloads. Upload hello.txt, boo.html renamed `boo.txt`, and dot.png: all `201`. Downloading boo.txt runs nothing. A fourth upload, edge.txt, gets `409`.
4. Dev cannot download mira's IDs (`404`). Dev uploads edge.txt and hello.txt. Then send two dev.txt uploads together: one `201`, one `409`. Restart. Mira's hello.txt downloads unchanged; signed out gets `401`.

## Hints

- The sender's filename and content type are claims, not proof.
- Reserve a quota place as part of saving.

## Extra challenge

Re-encode PNG images with a trusted library to discard unwanted extra data.
