# find-my-class-project-for-soft-skill_CADT

G35 in softskill Tuesday group  
Concept: a QR code for students to navigate through the school with ease and without worry.

## Shared locations setup

The normal page and `?edit` page read the same locations from Firebase Cloud Firestore. Visitors can search, open a location, show walking distance, and get walking directions. Only Google accounts whose Firebase user ID is explicitly approved can add or remove locations.

1. Create a Firebase project, add a Firestore database, and enable **Google** under Authentication > Sign-in method. Register the URL hosting this page as an authorized domain in Authentication settings.
2. In Firebase project settings, copy the web app configuration into `FIREBASE_CONFIG` in `index.html` (`apiKey`, `authDomain`, and `projectId`). These are Firebase client settings, not admin credentials.
3. Deploy `firestore.rules` from this repository to the project's Firestore database. Replace `REPLACE_WITH_EDITOR_UID` in the rules with the approved editor's Firebase Authentication UID.
4. Open the deployed site with `?edit`, sign in with that Google account, and copy the UID shown if the account is not approved yet. Put the same UID in `EDITOR_UIDS` in `index.html`, then publish that configuration.

Firestore permits public reads for the normal map but allows writes only from the configured UID; the edit-only controls are not the security boundary. Do not loosen the rules to public writes. Firebase must be configured and the rules deployed before shared locations can be saved.
