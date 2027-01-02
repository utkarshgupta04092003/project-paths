# Security

These are defensive projects. In 01 to 10 you mostly build something weak, show the flaw harmlessly, fix it and prove the fix. In 11 to 30 you build safety tools and safe features, such as policy checks, account recovery, encrypted storage, browser rules and signed messages. They suit students who can write simple programs and want to build safer ones. Afterwards you can spot common weaknesses, design protections and test that they keep working.

## Before you start

Know the basics of one programming language. Many projects also need web requests, forms or cookies, and some need SQL. Install a language runtime, a code editor, a web browser with developer tools, a way to send hand-written HTTP requests, a database and version control. Project 20 also needs an identity provider (sign-in server) that runs on your computer. Project 23 needs an image library and a metadata reader, project 25 a Chromium browser such as Chrome, and project 28 a tool or library that creates test certificates. Use vetted libraries for password hashing and cryptography, and never invent your own.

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
| [11. Role Policy Matrix](11-role-policy-matrix/) | Least privilege and role reviews | 6–9 hours |
| [12. Protecting Sensitive Log Fields](12-protecting-sensitive-log-fields/) | Allowlisted logs and keyed pseudonyms | 7–10 hours |
| [13. Private Data Retention Job](13-private-data-retention-job/) | Retention rules, holds and safe reruns | 8–11 hours |
| [14. Secure Config Review Gate](14-secure-config-review-gate/) | Layered settings and release rules | 8–12 hours |
| [15. Consent Receipt Store](15-consent-receipt-store/) | Consent history, versions and withdrawal | 9–13 hours |
| [16. Account Recovery Workflow](16-account-recovery-workflow/) | One-time reset tokens and session ending | 10–14 hours |
| [17. Encrypted Local Notes](17-encrypted-local-notes/) | Library encryption, keys and tamper checks | 11–15 hours |
| [18. Scoped Service Credentials](18-scoped-service-credentials/) | Limited keys, rotation and revocation | 11–15 hours |
| [19. Dependency Trust Report](19-dependency-trust-report/) | Dependency graphs and release trust rules | 12–17 hours |
| [20. Delegated Calendar Access](20-delegated-calendar-access/) | OpenID Connect and limited access | 14–19 hours |
| [21. Security Incident Evidence Log](21-security-incident-evidence-log/) | Audit trails, hash chains and triage | 13–18 hours |
| [22. Honest Link Viewer](22-honest-link-viewer/) | Showing where a link really goes | 8–12 hours |
| [23. Photo Privacy Exporter](23-photo-privacy-exporter/) | Metadata removal, safe exports | 10–15 hours |
| [24. Safe Error Reply Desk](24-safe-error-reply-desk/) | Error disclosure, request IDs | 8–12 hours |
| [25. Browser Feature Permissions Lab](25-browser-feature-permissions-lab/) | Permission policy for camera and microphone | 8–12 hours |
| [26. Share Data with One Site](26-share-data-with-one-site/) | Cross-origin rules | 9–13 hours |
| [27. Approved Destination Gateway](27-approved-destination-gateway/) | Limiting where a server may connect | 10–15 hours |
| [28. Local Certificate Checker](28-local-certificate-checker/) | Certificate trust, names, dates | 10–15 hours |
| [29. Second Login Step](29-second-login-step/) | One-time codes, reuse and time windows | 10–15 hours |
| [30. Trusted Webhook Receiver](30-trusted-webhook-receiver/) | Signatures, replay rejection | 10–15 hours |

## Suggested order

Start with 01 and 02, then follow the numbers. If you are short of time, choose 01, 03 and 05. Save 10 until you have finished several others.

Projects 11 to 15 are command-line tools or small stores, and are a gentle next step: 11, 12 and 14 apply safety rules; 13 and 15 manage private data. Projects 16 to 18 protect accounts, notes and program keys. Try 02 before 16, and 05 before 20. Projects 19 to 21 combine several ideas.

Projects 22 to 30 can be done in any order after 01 and 02, using these paths:

- What people see and share: 22, 23, 24.
- Browser rules: 25, 26. Try 06 first.
- Server connections and messages: 27, 28, 30.
- Sign-in: 29, after 16 if you can.

[See all categories](../README.md)
