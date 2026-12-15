# find-my-class-project-for-soft-skill_CADT

G35 in softskill Tuesday group  
Concept: a QR code for students to navigate through the school with ease and without worry.

## Shared locations setup

The normal page and `?edit` page read the same locations from Firebase Cloud Firestore. Visitors can search, open a location, show walking distance, and get walking directions. Anyone can add, edit, or remove locations on the `?edit` page.

1. Create a Firebase project and add a Firestore database.
2. In Firebase project settings, copy the web app configuration into `FIREBASE_CONFIG` in `index.html` (`apiKey`, `authDomain`, and `projectId`). These are Firebase client settings, not admin credentials.
3. Deploy `firestore.rules` from this repository to the project's Firestore database.

Open the deployed site with `?edit` to show the add, edit, remove, and copy controls. Firestore rules cannot verify a URL query parameter, so these rules allow anyone to write to the locations document, even without the `?edit` link. Do not use this setup for sensitive data. Firebase must be configured and the rules deployed before shared locations can be saved.

If Firebase is not configured, seed locations in `PLACES` are shown by default. Locations added, edited, or removed are saved in the current browser and remain searchable there, but are not shared with other visitors.
