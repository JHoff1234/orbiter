# Orbiter

A private social map for a small group of friends: a shared world with islands for chat, plans, photos, notes and games.

**Open it:** https://jhoff1234.github.io/orbiter/ (on a phone, use Share → Add to Home Screen).

- Sign in with email and password. Invite friends with the link in the app.
- Data is stored in Firebase (Firestore). `firestore.rules` holds the security rules; paste them into Firebase console → Firestore → Rules after any change.
- The Firebase web config in `index.html` is public by design; the rules are what protect the data.
