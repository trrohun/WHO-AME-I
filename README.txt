WHO AME I - GitHub Pages + Firebase Admin Publishing

Files:
- index.html: public site and admin panel
- firestore.rules: public reads, admin-only write
- storage.rules: public image read, admin-only image upload/delete

Setup:
1. Create a Firebase project (console.firebase.google.com).
2. Register a Web app and copy its Firebase config into index.html.
3. Enable Authentication > Email/Password.
4. Create the admin user in Authentication (Add user).
5. Enable Firestore Database and create database.
6. Enable Storage.
7. In Firebase Authentication, open your admin user and copy the UID.
8. Replace REPLACE_WITH_ADMIN_UID in firestore.rules and storage.rules with that UID.
9. Publish Firestore Rules and Storage Rules in Firebase console.
10. Deploy index.html to GitHub Pages.

Note: Firebase's config (including API key) is intended to be present in client-side web apps. Security is enforced by rules, not by hiding the config. Keep admin credentials private. Never set rules to unrestricted write.
