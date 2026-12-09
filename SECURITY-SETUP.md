# Security setup

The previous browser-side admin password was exposed in public Git history. Rotate it anywhere it was reused. Do not use the old credential. Removing it from current source does not purge history.

The admin page now uses Firebase email/password authentication and requires the boolean custom claim `admin: true`. Configure Email/Password in Firebase Authentication, create the intended administrator account with a new strong password, and assign the claim from a trusted Admin SDK environment (never from the browser). Preserve any existing claims when assigning it. Sign out and back in after assigning the claim.

Review the committed firestore.rules against your current deployed rules before applying. It intentionally allows public reads of siteConfig/main only and restricts its writes to admins. Merge with any legitimate existing rules for other collections; do not overwrite unrelated production rules. Deploy to the verified Firebase project through your authenticated Firebase console or CLI. Never place Admin SDK credentials in Git.

Verify in a test project that unauthenticated and ordinary authenticated writes fail, authorized admin writes succeed, and public site settings reads succeed. Until rules are deployed, the frontend alone is not a security boundary.
