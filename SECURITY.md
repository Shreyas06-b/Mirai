# Security notes

- This repository must remain private during development unless the owner explicitly chooses otherwise.
- Never commit Firebase service-account credentials, private keys, OAuth client secrets, real student records, or `.env.local`.
- Firebase browser configuration is not an authorization boundary; enforce access with Firebase Authentication and Firestore Security Rules.
- Every student's records must be scoped to their authenticated Firebase UID.
- Do not add broad operator/admin access to private student records. Any future support access must be narrowly scoped, consent-based and enforced server-side.
