MIRAI — Firebase connection setup

WHAT IS INCLUDED
- Google sign-in and sign-out using Firebase Authentication.
- Returning-user sign-in.
- Student profile and app-state sync to Firestore at users/{Firebase UID}.
- Firestore rules that let each student access only their own user document.

BEFORE TESTING
1. Open Firebase Console → Authentication → Sign-in method.
2. Enable the Google provider and save.
3. Open Authentication → Settings → Authorised domains.
4. Add: shreyas06-b.github.io
5. Open Firestore Database → Rules.
6. Publish the contents of firestore.rules from this folder.
7. Replace the existing index.html in your GitHub repository with this index.html and push/commit it.
8. Open https://shreyas06-b.github.io/Mirai/ after GitHub Pages redeploys.

IMPORTANT
- The Firebase Web config is browser configuration. Do not add Firebase Admin SDK service-account JSON, private keys, OAuth client secrets, passwords, or real student data to this public GitHub repository.
- The rules in this folder secure the users/{uid} documents. If you later add separate collections/subcollections, add and test matching rules before storing data there.
- The current prototype keeps its existing local browser features. It syncs the app state to Firestore for the signed-in user's document; timetable image data is intentionally excluded from cloud sync.
- This does NOT create a secure admin dashboard or grant admin privileges. Admin access must be assigned using a trusted backend and custom claims, never by checking an email in browser code.
- Analytics is not initialized in this build because it is not needed for sign-in/profile sync.
- This build uses Firebase JS SDK 10.14.1 from Google's CDN and requires an internet connection.
