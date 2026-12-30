# Security

These are defensive labs: you build a small weak app, show the flaw harmlessly, fix it and prove the fix. They suit students who can write simple programs and want to build safer ones. Afterwards you can spot common weaknesses, repair them and test that they stay repaired.

## Before you start

Know the basics of one programming language. Later projects also need web requests, forms, cookies and SQL. Install a language runtime, a code editor, a web browser with developer tools, a way to send hand-written HTTP requests, a database and version control. Use vetted libraries for password hashing and cryptography.

Test only apps you own and run on your own computer. Use the made-up data and harmless inputs given.

## Projects

| Project | What you'll practice | Time |
| :--- | ---: | ---: |
| [01. Password Storage Upgrade](01-password-storage-upgrade/) | Password hashing and safe data upgrades | 5–7 hours |
| [02. Safe Login and Sessions](02-safe-login-and-sessions/) | Session IDs, cookies and expiry | 7–10 hours |
| [03. Injection Repair Lab](03-injection-repair-lab/) | Query parameters and allowed lists | 8–11 hours |
| [04. Safe Comment Wall](04-safe-comment-wall/) | Output encoding and browser rules | 8–12 hours |
| [05. Access Control Audit](05-access-control-audit/) | Server-side permissions and test tables | 10–14 hours |
| [06. Forged Request Defense](06-forged-request-defense/) | Request tokens and origin checks | 10–15 hours |
| [07. Safe File Upload Desk](07-safe-file-upload-desk/) | File checks, storage and downloads | 12–17 hours |
| [08. Secret Leak Scanner](08-secret-leak-scanner/) | Text rules, safe reports and commit checks | 12–18 hours |
| [09. Login Abuse Detector](09-login-abuse-detector/) | Time windows, blocking and alerts | 16–22 hours |
| [10. Threat Model and Repair Lab](10-threat-model-and-repair-lab/) | Risk analysis and repairing a whole app | 28–40 hours |

## Suggested order

Start with 01 and 02, then follow the numbers. If you are short of time, choose 01, 03 and 05. Save 10 until you have finished several others.

[See all categories](../README.md)
