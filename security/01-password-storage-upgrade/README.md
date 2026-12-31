# 01. Password Storage Upgrade

Build a tiny sign-up and login program that stores passwords badly, then repair it. It shows new developers how to protect users if the stored data leaks.

**Time:** about 5–7 hours

Before you start, you should know how to write functions, read and write a file, and add a package to your project.

Test only this program, on your own computer, with the made-up accounts below.

## What to build

- A command or small page can register and log in. Names are 3–20 lowercase letters. Passwords are 8–64 characters. A repeated name or an invalid value is rejected and changes nothing.
- A wrong password and an unknown name give the same message: `wrong name or password`.
- Replace plain passwords with password hashes (one-way scrambled forms). Use a vetted password hashing library, such as one for Argon2id, scrypt or bcrypt. Never write your own. Each hash gets its own random salt (extra random data).
- An upgrade command converts old records and reports `N upgraded, M already safe`.
- A damaged hash makes login fail with the same message, without a crash.
- Accounts survive a restart.

## Sample weak code and accounts

Type this in your language. Each record has `name` and `password`.

```text
register(name, password):
  if a user has this name: return "name taken"
  add {name, password} to users; save users to a file
login(name, password):
  if a user has this name and this exact password: return "ok"
  return "wrong name or password"
```

| Name | Password |
| :--- | ---: |
| mira | river-lamp-42 |
| dev | river-lamp-42 |
| noor | quiet-stone-77 |

## Build and check

1. Build the weak program and register all three. Open the saved file. Searching for `river-lamp-42` finds it twice. `short77` as a new password is rejected.
2. Add hashing and the upgrade command. A safe record has `passwordHash` and no `password`. Run the upgrade: `3 upgraded, 0 already safe`. Run it again: `0 upgraded, 3 already safe`.
3. Search the file again for both sample passwords and find nothing. The hashes for mira and dev differ. All three can log in, also after a restart. Mira with `quiet-stone-77` and unknown `zed` get the same message.
4. Register `ana` with `green-kite-19`: her record has only a hash. Then damage mira's stored hash by hand. Mira cannot log in, the program keeps running, and dev can still log in.

## Hints

- Let the library create and check the whole stored text, including salt and settings.
- Write the upgraded data to a new file before replacing the old one, and leave no plain-text copy behind.

## Extra challenge

Raise the hashing cost. Upgrade each older hash after that user's next successful login.
