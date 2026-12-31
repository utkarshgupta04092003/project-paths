# 17. Biometric Lock for a Journal

Build a private journal that opens with a fingerprint, face or device passcode. It helps someone hand over an unlocked phone without showing their notes.

**Time:** about 11–16 hours

Before you start, you should know how to save text and react when an app leaves or returns to the screen.

## What to build

- Start locked, also after the app is killed. A locked app shows no titles or text. Editing drafts are saved and reappear after unlocking.
- Use the platform's local authentication (the phone checks the person; your app only gets the result). Offer the device passcode if biometrics are unavailable. With no screen lock at all, stay locked and explain.
- After three failed biometric tries, allow only the passcode. Any success resets the count. Cancel is not a failure.
- **Lock after** can be Immediately, 30 seconds (default) or 5 minutes. On return, lock if time away is at least that long. Changing the phone's date or time must not affect this.
- Deleting an entry, or choosing a longer lock time, needs a success less than 30 seconds old. Otherwise authenticate first. Deletion also asks for confirmation.
- Hide journal content in the app switcher as far as your platform allows.
- A test mode replaces authentication with choices (Success, Failed, Cancel, No biometrics, No screen lock), has separate elapsed time and calendar time, and can act out "leave for N seconds".

## Sample entries

Add `Moon`, `Tide`, `Kite`, `River` and `Lamp`, each with one made-up sentence.

## Build and check

1. Restart. No titles show. Choose Cancel: locked. Choose Failed twice, then Success: five entries. Restart, choose No biometrics: the passcode option appears.
2. Unlock. Leave for 29 seconds: still open. Leave for 30: locked. Unlock, leave, advance 31 seconds and set the calendar back one hour: locked.
3. Unlock, advance 29 seconds and delete Moon: confirmation only. Advance 1 second and delete Tide: authentication is asked. Cancel: Tide stays. Try again with Success, then confirm. Three entries remain. Choose 5 minutes: no prompt. Leave 299 seconds: open. Leave 300: locked.
4. Choose Failed three times: biometrics are off. Passcode success opens the app. Choose Immediately. Type `half done` into Kite without saving, leave and return: locked, and the draft is back after unlock. Force-close and reopen: locked, and the draft is still there after unlock. Restart once more and choose No screen lock: the app stays locked.

Check the app switcher on an emulator or simulator. Optional: many can fake a fingerprint or face, so try the real system prompt there or on a phone.

## Hints

- Keep "locked or open" in one place that every screen asks.
- The system's own prompt may make your app briefly inactive. Do not let that start a lock loop.
- This hides the screen; it does not encrypt the files. Do not promise more.

## Extra challenge

Encrypt entries using a key kept in the platform's secure key storage.
