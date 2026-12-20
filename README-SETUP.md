# Cybersecurity Student Register — Free Firebase setup

This version uses Firebase Realtime Database and Firebase Authentication. It does **not** require a UID to be manually copied and does **not** use Cloud Functions or the Blaze plan.

## What it does
- Public page: students submit full name and matriculation number.
- Public page: shows only a registration counter, not the student directory.
- Admin page: `admin.html`; sign in with the approved admin email and password to view, search, copy, and export records.
- Matriculation number is the record key, so duplicate matric numbers are rejected by the database.

## One-time Firebase Console setup (Spark/free plan)
1. Open the Firebase project `pos-store-29e58`.
2. In **Authentication → Sign-in method**, enable **Anonymous** and **Email/Password**.
3. In **Authentication → Users**, create the administrator account using `michaelweb030@gmail.com` and a strong password. Verify that email address. The admin UID does not need to be copied or entered anywhere.
4. Open **Realtime Database → Rules**. Replace the rules with the contents of `database.rules.json`, then publish.
5. In Realtime Database → Data, create `public_count` with numeric value `0` if it does not already exist.
6. Host `index.html` and `admin.html` on the same HTTPS hosting site. Public users use the homepage; keep the admin page URL private and do not link it publicly.

## Important security notes
- The complete student directory is readable only by the verified admin email specified in the rules.
- The counter is public. Because this no-Blaze version has no trusted server function, its increment is performed by the browser after a successful registration. Database rules require each counter write to increase by exactly one, but a technically capable visitor could still inflate the displayed counter. Do not treat the public counter as an audited official total.
- Public registration can be abused with repeated anonymous accounts. Review submissions regularly. Strong server-side abuse prevention and a tamper-proof count require a trusted backend service; this version intentionally avoids paid Cloud Functions.
- The public page cannot prevent a student from taking a screenshot of their own confirmation or copying what they personally entered. It does prevent public browsing of the full directory.
- Keep the database rules private to the intended administrator email. If the admin email changes, update the email in both the rules and `admin.html` setup instructions.

## Existing data
The new records are stored under `cybersecurity_students/{NORMALIZED_MATRIC_NUMBER}`. Existing records in the old `cybersecurity_students` structure that were keyed by push IDs may need a one-time manual migration before switching over. Export/back up the old data first.
