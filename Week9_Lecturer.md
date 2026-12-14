# QHO640 Week 8 – CampusBites Firebase Lab

**Duration: 120 minutes.** Continue your existing Next.js project. Use your own authorised Firebase teaching project on Spark. Do not use real customer data, enable billing or share account credentials. The original middleware exercise remains in `README-middleware.md`; its older Firebase instructions are superseded by this guide.

## Before class: lecturer reset (optional)

Do not delete a database that contains important data. For a clean demonstration, open Firebase Console > Databases and storage > Firestore > `(default)` > Data. Delete only the old fictional collections (collection menu > Delete collection, confirm the name). This keeps the existing database and web app. For a complete reset, use the three-dot menu above the Data table > Delete database, confirm the database ID, and wait approximately five minutes before recreating `(default)`. Disable delete protection first if enabled and you have permission. Create Standard edition, default ID, London `europe-west2` (or the approved region), Production mode. Publish the rules below. Deleting Firestore does not delete Firebase Authentication users; manage those separately only if necessary. No reset is required for students with an empty database. [Official database guide](https://firebase.google.com/docs/firestore/manage-databases).

## Mission 1 — Connect Firebase (15 min)

1. Extract the starter ZIP and open the `campusbites-week8` folder in VS Code. Open Terminal > New Terminal. Check `node -v` (22 or 24 LTS) and `npm -v`.
2. Run `npm install` (Firebase is included in package.json). For an older copy of the project, run `npm install firebase` as well.
3. In Firebase Console, Project settings > General > Your apps > your web app > SDK setup and configuration > Config. Copy the four values into a new `.env.local` file next to package.json (not inside app). If you already have `.env`, move the four values into `.env.local` and avoid conflicting duplicates. Use your own project values, not the lecturer's.

```dotenv
NEXT_PUBLIC_FIREBASE_API_KEY=YOUR_API_KEY
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
NEXT_PUBLIC_FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
NEXT_PUBLIC_FIREBASE_APP_ID=YOUR_APP_ID
```

4. Open `lab-steps/00-firebase.txt`, copy all its code and replace the contents of the existing root `firebase.js`. Save. Do not create a second firebase.js under lib. The file initialises Firebase once and provides `db` and `auth`. No Analytics import is needed. Firebase web config is public client configuration, not an admin credential; never add a service-account key to this file or to NEXT_PUBLIC variables.
5. Run `npm run dev`. Open http://localhost:3000 and check the existing menu. Restart the server after changing environment variables (Ctrl+C then npm run dev). Use localhost consistently.

## Mission 2 — Create the cloud menu (15 min)

1. Firebase Console > Databases and storage > Firestore. If not created, choose Create database, Standard edition, `(default)`, approved region, Production mode. If the database already exists, click its name. Do not upgrade to add another database.
2. Open Rules. Copy the entire local `firestore.rules` file into the editor and click Publish. Use only a dedicated teaching database: replacing rules in an unrelated project could disrupt its applications. Do not enable public writes.
3. Open Data > Start collection. Collection ID: `publicMenu` (case-sensitive). Document ID: `wrap`. Add the following fields and click Save.

| Field | Type | Value |
|---|---|---|
| name | string | Chicken Wrap |
| price | number | 5.5 |
| available | boolean | true |

4. In the same collection click Add document, repeat for `coffee` (Iced Coffee, 3.2, true) and `bowl` (Rice Bowl, 6, true). Use number and boolean field types, not strings.

A collection is like a menu folder, a document is one meal card, and a field is one detail on the card. The console uses your project permissions; the website is restricted by rules.

## Mission 3 — Read from Firestore (15 min)

1. Open `lab-steps/01-read-menu.txt` and copy all code into `app/cloud-menu/page.js`, replacing its contents. Save.
2. Click Cloud Menu or open http://localhost:3000/cloud-menu. Expect three meals and Connected to Firestore. An empty menu means no documents were found, not necessarily a connection error.
3. Change the wrap price to 6 in the console. Refresh the browser and check the new price.

`collection()` selects a folder, `getDocs()` reads its documents once, `d.data()` gets fields, `map()` creates meal cards, `useState()` stores the result and `useEffect()` runs the request after the page loads. This is a real read, unlike the local array in `lib/meals.js`.

## Mission 4 — Make it live (15 min)

Replace the same `app/cloud-menu/page.js` with all code from `lab-steps/02-live-menu.txt`. Save. Open the cloud menu in two browser tabs. In Firestore, change `wrap.available` to false. Both tabs should show Sold out without a refresh. Change it back to true. Add a fourth meal if time permits.

`onSnapshot()` listens for changes instead of reading once. Returning the unsubscribe function from `useEffect` stops the listener when the page is removed. A real food delivery app uses this pattern for stock or order status. Reads and listeners count toward Firestore usage; stay within free quotas.

## Mission 5 — Google login (20 min)

1. Firebase Console > Authentication > Get started (if needed) > Sign-in method > Add new provider > Google. Enable, choose a project support email and Save. If a consent screen is required, follow the console instructions using an authorised account. Do not create or share OAuth secrets.
2. Authentication > Settings > Authorized domains > Add domain > `localhost` (no port or http). New projects may not include localhost by default. Use only for local development.
3. Replace `app/account/page.js` with the contents of `lab-steps/03-google-login.txt`. The starter already has a My Account navigation link; if using the original ZIP, add `<Link href="/account">My Account</Link>` inside the existing nav in `app/layout.js`.
4. Visit http://localhost:3000/account. Click Sign in with Google, choose your authorised account and complete the popup. Expect a welcome message. In Firebase Authentication > Users, verify the new user and UID. Refresh, then sign out and sign in again. No passwords are stored by CampusBites.

`GoogleAuthProvider` selects Google, `signInWithPopup` opens the identity provider, `onAuthStateChanged` tracks the signed-in user and `signOut` ends the local sign-in. Google proves identity; Firebase supplies a UID. The account UI is not a server-side Next.js route guard.

## Mission 6 — Save personal data (25 min)

1. Copy `lab-steps/04-favourites.txt` into a new `components/Favourites.jsx` file (replace if present). Copy `lab-steps/04-account-favourites.txt` into `app/account/page.js`. Save both. The account now passes the authenticated user's UID to the favourites component.
2. Sign in and select Chicken Wrap. Enter `Extra spicy` and click Save favourite. In Firestore Data, open `users` > your UID > `favourites` > generated document ID. A parent user document may appear italic/nonexistent because only the subcollection was written; this is normal.
3. Enter `No onions` in the note field, click Update note from form on the saved card. Verify the document changes. Click Remove and verify it disappears. Add another favourite, refresh and check that it persists.

| Operation | SDK function | Meaning |
|---|---|---|
| Create | setDoc | Save a new document at a generated ID |
| Read | onSnapshot | Listen to your own favourites |
| Update | updateDoc | Change the note |
| Delete | deleteDoc | Remove the document |

The meal choices are intentionally fixed sample data to keep this exercise short. Extension: use the live publicMenu collection to populate the select input. No real orders or payments are processed.

## Mission 7 — Security challenge (15 min)

1. Sign out. Cloud Menu remains readable; favourites are no longer shown. Sign in again and check your saved item.
2. Open Firestore > Rules > Rules playground (if available). Simulate a get on `/publicMenu/wrap` with authentication off: allowed. Simulate a create on `/publicMenu/test` as a guest: denied. Simulate a get on `/users/your-uid/favourites/example` with authentication off: denied. Enable authentication and enter your actual UID: allowed. Repeat with a different fictional UID: denied. These are rule simulations, not real writes. If unavailable, explain each result from the rules and optionally test using a second authorised account in a separate browser profile on your own project.
3. Explain `request.auth != null` (signed in), `request.auth.uid == uid` (owns this path) and field validation. All other paths are denied. Never replace the rules with `allow read, write: if true`.
4. Optional middleware recap: `proxy.js` is still the previous routing exercise; its demo membership cookie is not Firebase authentication. Firebase browser requests go directly to Firestore, not through Next.js Proxy. Protecting existing Next.js backend APIs would require server-side token verification and authorisation; not part of today's lab.

## Troubleshooting

| Problem | Action |
|---|---|
| Module not found: firebase | Run npm install in the folder containing package.json |
| Fill in .env.local | Check all four values, save, restart Next.js |
| Missing or insufficient permissions | Check project ID, default database, collection case, published rules and signed-in UID |
| Empty menu | Check publicMenu documents and field names |
| auth/unauthorized-domain | Add localhost in Authentication settings |
| auth/operation-not-allowed | Enable Google provider |
| Popup blocked or account policy | Allow popup if permitted, use approved account; otherwise pair with lecturer and observe, do not bypass university restrictions |
| Port 3000 busy | Stop your previous dev server or use the URL printed by Next.js |
| Firebase unavailable | Continue using /menu and inspect supplied code; lecturer demonstrates live connection when available. Offline work is not evidence of a cloud connection. |

## Evidence before finishing

Show the lecturer: three cloud meals, live stock change, Google user in Authentication, saved favourite in Firestore, update/delete result and one denied rules simulation. Do not submit screenshots containing personal account details or credentials. Keep your .env.local out of Git. The completed reference ZIP is for recovery or lecturer demonstration; the starter requires the above steps.

Official references: [Firestore quickstart](https://firebase.google.com/docs/firestore/quickstart), [Google sign-in](https://firebase.google.com/docs/auth/web/google-signin), [security rules](https://firebase.google.com/docs/firestore/security/get-started).
