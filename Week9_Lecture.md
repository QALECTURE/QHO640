# QHO640 Week 8 - Continuation | CampusBites Cloud Lab

**120 minutes | 7 missions | Live coding**

**Your job:** Turn CampusBites into a cloud-connected food app. Follow each mission in order. Work in pairs if needed. One student codes, the other checks the result. Swap roles after Mission 4.

Use your existing `campusbites-week8` folder and your own Firebase teaching project (Spark). No billing or real customer data. Keep `.env.local` out of Git. No new starter or extra files to download. Keep your existing middleware work.

| Mission | Time | Result |
|---|---|---|
| 1. Connect | 00-15 | Firebase SDK configured |
| 2. Create data | 15-30 | Three meals in Firestore |
| 3. Read | 30-45 | Cloud menu on website |
| 4. Listen | 45-60 | Live stock changes |
| 5. Sign in | 60-80 | Google account login |
| 6. CRUD | 80-105 | Personal favourites |
| 7. Secure | 105-120 | Access rules tested |

## Before class: reset (lecturer only)

Skip this if your database is empty. Back up anything important first.

1. Open [Firebase Console](https://console.firebase.google.com/), select your teaching project, then Firestore > `(default)` > Data.
2. Select an old fictional collection. Open its three-dot menu > Delete collection. Confirm its name. Repeat only for disposable collections.
3. For a full reset, use the database menu above the Data table > Delete database. Confirm the database ID. If deletion protection is enabled, an authorised administrator must disable it first.
4. Wait about five minutes before recreating the same database ID. Follow Mission 2 to recreate it and publish rules.

Deleting Firestore does not delete the web app or Authentication users. No need to delete the Firebase project. [Official database guide](https://firebase.google.com/docs/firestore/manage-databases).

## Mission 1: Connect Firebase (15 min)

**Think:** Firebase is like the restaurant's external information service. The SDK is the set of tools our JavaScript uses to communicate with it.

### 1. Open the project

**VS Code shortcuts:** Select all: Ctrl+A / Cmd+A. Save: Ctrl+S / Cmd+S. Open the code panel below each step and copy the entire block. Only paste bash commands into Terminal.

1. VS Code > File > Open Folder > your existing `campusbites-week8` (contains `package.json`). Do not create a new project.
2. Select Terminal > New Terminal. Run each command separately.

```bash
node -v
npm -v
npm install
npm install firebase
```
Use Node 22 or 24 LTS. If missing, ask your lecturer. Firebase is not in the original package.json, so the last command is required.

### 2. Connect your own project

1. Open [Firebase Console](https://console.firebase.google.com/). Select your project. If you have not registered a web app, use Project overview > Add app > Web (`</>`), enter a nickname and register it. Hosting is not needed.
2. Open Project settings > General > Your apps > your web app > SDK setup and configuration > Config.
3. VS Code > project root > `.env.local`. If missing: right-click root > New File > `.env.local`. If using `.env`, move the four values into `.env.local` and remove conflicting duplicates.
4. Paste the template below or check your existing values. Map apiKey, authDomain, projectId and appId from your console. Quotes optional; no commas. Save.

```dotenv
NEXT_PUBLIC_FIREBASE_API_KEY=YOUR_API_KEY
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
NEXT_PUBLIC_FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
NEXT_PUBLIC_FIREBASE_APP_ID=YOUR_APP_ID
```

### 3. Initialise Firebase

**VS Code: Replace `firebase.js`**

Explorer > root `firebase.js` (already exists). Select all, paste the full code below and save.

<details>
<summary>Full commented code: firebase.js</summary>


```javascript
import { initializeApp, getApps, getApp } from 'firebase/app';
import { getFirestore } from 'firebase/firestore';
import { getAuth } from 'firebase/auth';

// Read the four settings from .env.local. These identify your Firebase project.
const config = {
  apiKey: process.env.NEXT_PUBLIC_FIREBASE_API_KEY,
  authDomain: process.env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN,
  projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
  appId: process.env.NEXT_PUBLIC_FIREBASE_APP_ID,
};

// Call from browser effects or event handlers, not during server rendering.
// Call this function when the browser needs Firebase.
export function getFirebase() {
  // Stop early if any configuration value is missing.
  if (Object.values(config).some(value => !value || value.startsWith('YOUR_'))) {
    throw new Error('Fill in .env.local and restart Next.js.');
  }
  // Reuse an existing Firebase app during development, or initialise a new one.
  const app = getApps().length ? getApp() : initializeApp(config);
  // Return the database and authentication SDK objects.
  return { db: getFirestore(app), auth: getAuth(app) };
}
```

</details>
Use the existing root file, not `lib/firebase.js`. No Analytics import is needed. Web config identifies the project; it is not an admin secret. Never expose service-account credentials.

### 4. Start CampusBites

```bash
npm run dev
```
Open [localhost:3000](http://localhost:3000). Check the existing Menu page. Keep the terminal running. After changing `.env.local`, stop with Ctrl+C and run `npm run dev` again. Use localhost consistently (or the port printed by Next.js).

**Checkpoint:** Existing menu loads. Actual Firebase connectivity is verified in Mission 3.

## Mission 2: Create the cloud menu (15 min)

**Think:** Collection = menu folder. Document = one meal card. Field = one detail, such as price.

### 1. Create or open Firestore

1. Firebase Console > Databases and storage > Firestore. If you already have `(default)`, click it.
2. Otherwise click Create database. Choose Standard edition, `(default)`, London `europe-west2` or approved region, Production mode. Click Create. Do not upgrade to add a second database.

### 2. Give the website permission to read

1. VS Code > root `firestore.rules` > select all > paste the full rules below > save. Copy the updated file.
2. In Firebase Console open Firestore > Rules. Replace the editor contents, then click Publish. Only do this in your dedicated teaching project.

<details>
<summary>Full commented Firestore rules</summary>


```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Public menu: visitors can read, but cannot write.
    match /publicMenu/{id} {
      allow read: if true;
      allow write: if false;
    }
    // Private favourites: the signed-in UID must match the path.
    match /users/{uid}/favourites/{mealId} {
      allow read, delete: if request.auth != null && request.auth.uid == uid;
      // Writes must also contain only valid name and note fields.
      allow create, update: if request.auth != null && request.auth.uid == uid
        && request.resource.data.keys().hasAll(['name', 'note'])
        && request.resource.data.keys().hasOnly(['name', 'note'])
        && request.resource.data.name is string
        && request.resource.data.name.size() > 0
        && request.resource.data.name.size() <= 80
        && request.resource.data.note is string
        && request.resource.data.note.size() <= 120;
    }
  }
}
```

</details>

Everyone can read the menu, but only project administrators can edit it through the console. Signed-in users can manage their own favourites through the app. Other access is denied. Never enable public writes.

### 3. Add three meals

1. Open Data > Start collection. Enter `publicMenu` (exact spelling). Click Next.
2. Document ID: `wrap`. Add the three fields below, selecting each type from the dropdown. Click Save.

| Field | Type | Value |
|---|---|---|
| name | string | Chicken Wrap |
| price | number | 5.5 |
| available | boolean | true |

3. Select `publicMenu` > Add document. Repeat with the following IDs and the same field names and types.

| ID | name (string) | price (number) | available (boolean) |
|---|---|---|---|
| coffee | Iced Coffee | 3.2 | true |
| bowl | Rice Bowl | 6 | true |

**Checkpoint:** Three documents appear under `publicMenu`. `true` must be a boolean, not text. The console uses project administrator permissions; the website uses security rules.

## Mission 3: Read the menu (15 min)

**Think:** Previously, meals came from `lib/meals.js`. Now the browser asks Firestore for the latest saved menu.

### 1. Build the page

**VS Code: Replace `app/cloud-menu/page.js`**

Explorer > app > cloud-menu > `page.js`. Select all, paste the full code below and save.

<details>
<summary>Full commented code: app/cloud-menu/page.js</summary>


```jsx
'use client';
import { useEffect, useState } from 'react';
import { collection, getDocs } from 'firebase/firestore';
import { getFirebase } from '@/firebase';

export default function CloudMenu() {
  // Start with an empty array. React will display meals when data arrives.
  const [meals, setMeals] = useState([]);
  // Keep a message on screen so we can see loading, success or errors.
  const [status, setStatus] = useState('Loading...');
  // Run this after the component appears. Return a listener cleanup when applicable.
  useEffect(() => {
    // Define an asynchronous function to fetch data from the cloud.
    async function load() {
      try {
        const { db } = getFirebase();
        // Read the publicMenu collection once and wait for the result.
        const snapshot = await getDocs(collection(db, 'publicMenu'));
        // Convert Firestore documents into an array and update React state.
        setMeals(snapshot.docs.map(d => ({ ...d.data(), id: d.id })));
        setStatus('Connected to Firestore');
      } catch (error) { setStatus(error.message); }
    }
    load();
  }, []);
  // Render the interface using the current React state.
  return <section className="card">
    <h1>Cloud Menu</h1><p role="status">{status}</p>
    <div className="grid">{meals.map(meal => <article className="card" key={meal.id}>
      <h3>{meal.name}</h3><p>£{Number(meal.price).toFixed(2)}</p>
      <p>{meal.available ? 'Available' : 'Sold out'}</p>
    </article>)}</div>
  </section>;
}
```

</details>

| Code | Job |
|---|---|
| `collection()` | Select the menu folder |
| `getDocs()` | Read its documents once |
| `d.data()` / `d.id` | Get fields and document ID |
| `map()` | Turn documents into an array |
| `useState()` | Store the result for display |
| `useEffect()` | Run the request after the page loads |

### 2. Test your work

1. Open [Cloud Menu](http://localhost:3000/cloud-menu). Expect three meals and Connected to Firestore. An empty menu can mean the collection has no documents.
2. In Firebase Data > publicMenu > wrap, edit price to `6` (number). Save the change.
3. Refresh the browser. The price should now be £6.00.

**Checkpoint:** Change data without changing JavaScript. Ask your partner why a refresh was needed.

## Mission 4: Make it live (15 min)

**Think:** A food delivery app should tell customers when the last wrap sells out, without asking everyone to refresh.

### 1. Add a listener

**VS Code: Replace `app/cloud-menu/page.js`**

Explorer > app > cloud-menu > `page.js`. Replace the Mission 3 code with the full code below. Save.

<details>
<summary>Full commented code: app/cloud-menu/page.js</summary>


```jsx
'use client';
import { useEffect, useState } from 'react';
import { collection, onSnapshot } from 'firebase/firestore';
import { getFirebase } from '@/firebase';

export default function CloudMenu() {
  // Start with an empty array. React will display meals when data arrives.
  const [meals, setMeals] = useState([]);
  // Keep a message on screen so we can see loading, success or errors.
  const [status, setStatus] = useState('Loading...');
  // Run this after the component appears. Return a listener cleanup when applicable.
  useEffect(() => {
    try {
      const { db } = getFirebase();
      // Subscribe to menu changes. Returning this function stops the listener on unmount.
      return onSnapshot(collection(db, 'publicMenu'), snapshot => {
        // Convert Firestore documents into an array and update React state.
        setMeals(snapshot.docs.map(d => ({ ...d.data(), id: d.id })));
        setStatus('Live connection to Firestore');
      }, error => setStatus(error.message));
    } catch (error) { setStatus(error.message); }
  }, []);
  // Render the interface using the current React state.
  return <section className="card">
    <h1>Cloud Menu</h1><p role="status">{status}</p>
    <div className="grid">{meals.map(meal => <article className="card" key={meal.id}>
      <h3>{meal.name}</h3><p>£{Number(meal.price).toFixed(2)}</p>
      <p>{meal.available ? 'Available' : 'Sold out'}</p>
    </article>)}</div>
  </section>;
}
```

</details>

`getDocs()` reads once. `onSnapshot()` listens for changes. Returning the unsubscribe function from `useEffect` stops the listener when the page is removed.

### 2. Run the stock experiment

1. Open [Cloud Menu](http://localhost:3000/cloud-menu) in two tabs.
2. In Firebase Data > publicMenu > wrap, edit `available` to false (boolean). Save.
3. Watch both tabs. Do not refresh. Both should display Sold out.
4. Change it back to true. If time permits, add a fourth meal with the same fields.

**Checkpoint:** Both tabs update automatically. Reads and listeners consume Firestore quota, so keep the experiment small.

## Mission 5: Google login (20 min)

**Think:** Google checks your identity, Firebase gives you a unique user ID (UID), and CampusBites welcomes you. CampusBites never stores your Google password.

### 1. Enable Google

1. Firebase Console > Authentication > Get started (if needed) > Sign-in method > Add new provider > Google.
2. Enable Google. Choose a project support email. Click Save. If a consent screen is required, follow the console instructions with an authorised account. Do not create or share OAuth secrets.
3. Authentication > Settings > Authorized domains > Add domain. Enter `localhost` (no http or port). Save. New projects may not include it automatically.

### 2. Build the account page

**VS Code: Create `app/account/page.js`**

Explorer > right-click `app` > New Folder > `account`. Right-click `account` > New File > `page.js`. If already present, open it. Paste the full code below and save.

<details>
<summary>Full commented code: app/account/page.js</summary>


```jsx
'use client';
import { useEffect, useState } from 'react';
import { GoogleAuthProvider, signInWithPopup, onAuthStateChanged, signOut } from 'firebase/auth';
import { getFirebase } from '@/firebase';

export default function Account() {
  // A null user means no signed-in customer has been detected yet.
  const [user, setUser] = useState(null);
  // Wait for Firebase to finish checking the sign-in state.
  const [ready, setReady] = useState(false);
  // Keep a message on screen so we can see loading, success or errors.
  const [status, setStatus] = useState('');
  // Run this after the component appears. Return a listener cleanup when applicable.
  useEffect(() => {
    try {
      const { auth } = getFirebase();
      // Listen for login and logout. Return the unsubscribe function.
      return onAuthStateChanged(auth, current => {
        // Store the current user and mark the authentication check as complete.
        setUser(current); setReady(true);
      }, error => setStatus(error.message));
    } catch (error) { setStatus(error.message); }
  }, []);
  // Run when the customer clicks Sign in with Google.
  async function login() {
    try {
      setStatus('');
      // Ask Google to verify the customer through Firebase Authentication.
      await signInWithPopup(getFirebase().auth, new GoogleAuthProvider());
    } catch (error) { setStatus(error.message); }
  }
  // Sign out of this browser client.
  async function logout() {
    try { await signOut(getFirebase().auth); setStatus('Signed out'); }
    catch (error) { setStatus(error.message); }
  }
  // Render the interface using the current React state.
  return <section className="card">
    <h1>My Account</h1><p role="status">{status}</p>
    {!ready ? <p>{status ? 'Authentication unavailable. Check the error above.' : 'Checking sign-in...'}</p> : user ? <>
      <p>Welcome, {user.displayName || 'customer'}</p>
      <button onClick={logout}>Sign out</button>
    </> : <button onClick={login}>Sign in with Google</button>}
  </section>;
}
```

</details>

Explorer > app > `layout.js`. Find `<Link href="/cloud-menu">Cloud Menu</Link>` inside `<nav>`. Paste `<Link href="/account">My Account</Link>` directly below it. Save. Keep all existing links and the Link import.

```jsx
<Link href="/account">My Account</Link>
```

| Code | Job |
|---|---|
| `GoogleAuthProvider()` | Choose Google |
| `signInWithPopup()` | Open Google sign-in |
| `onAuthStateChanged()` | Detect login/logout |
| `signOut()` | Sign out of this client |

### 3. Test your work

1. Open [My Account](http://localhost:3000/account). Click Sign in with Google. Select your authorised account and finish the popup.
2. Expect a welcome message. In Firebase Console > Authentication > Users, find your new user and UID. Do not share personal account details.
3. Refresh the website. Check that you are still signed in. Sign out, then sign in again.

**Checkpoint:** Google login works. The account interface is not a server-side Next.js route guard.

## Mission 6: Save favourites (25 min)

**Think:** Your saved meals should remain after a refresh, and another customer should not see them. CRUD means Create, Read, Update and Delete.

### 1. Build the component

**VS Code: Create `components/Favourites.jsx`**

Explorer > right-click `components` > New File > `Favourites.jsx`. Paste the full code below and save.

<details>
<summary>Full commented code: components/Favourites.jsx</summary>


```jsx
'use client';
import { useEffect, useState } from 'react';
import { collection, doc, onSnapshot, setDoc, updateDoc, deleteDoc } from 'firebase/firestore';
import { getFirebase } from '@/firebase';

export default function Favourites({ uid }) {
  // Store the current list of saved favourites.
  const [items, setItems] = useState([]);
  // Set the initial meal choice in the form.
  const [name, setName] = useState('Chicken Wrap');
  // Store the note typed by the customer.
  const [note, setNote] = useState('');
  // Keep a message on screen so we can see loading, success or errors.
  const [status, setStatus] = useState('Loading favourites...');
  // Disable write buttons while an operation is running.
  const [busy, setBusy] = useState(false);
  // Run this after the component appears. Return a listener cleanup when applicable.
  useEffect(() => {
    try {
      const { db } = getFirebase();
      // Read and listen to only the signed-in customer's favourites path.
      return onSnapshot(collection(db, 'users', uid, 'favourites'), snapshot => {
        setItems(snapshot.docs.map(d => ({ ...d.data(), id: d.id })));
        setStatus('Favourites synced');
      }, error => setStatus(error.message));
    } catch (error) { setStatus(error.message); }
  }, [uid]);
  // Build a reference to one document under the current user UID.
  function ref(id) {
    return doc(getFirebase().db, 'users', uid, 'favourites', id);
  }
  // Run a database write, show errors and re-enable the buttons afterwards.
  async function run(action) {
    setBusy(true);
    try { await action(); setStatus('Saved to Firestore'); }
    catch (error) { setStatus(error.message); }
    finally { setBusy(false); }
  }
  // Create a favourite when the form is submitted.
  async function add(event) {
    // Prevent the browser from reloading the page.
    event.preventDefault();
    // Generate a new document ID and save the meal name and note.
    await run(() => setDoc(ref(crypto.randomUUID()), { name, note }));
  }
  // Render the form and the saved favourites list.
  return <div className="card">
    <h2>My Favourites</h2><p role="status">{status}</p>
    <form onSubmit={add} className="toolbar">
      <label>Meal<select value={name} onChange={e => setName(e.target.value)}>
        <option>Chicken Wrap</option><option>Rice Bowl</option><option>Iced Coffee</option>
      </select></label>
      <label>Note (fictional only)<input maxLength={120} value={note} onChange={e => setNote(e.target.value)} placeholder="Extra spicy" /></label>
      <button disabled={busy}>Save favourite</button>
    </form>
    <div className="grid">{items.map(item => <article className="card" key={item.id}>
      <h3>{item.name}</h3><p>{item.note || 'No note'}</p>
      <div className="actions">
        {/* Update only the note on this existing document. */}
        <button disabled={busy} onClick={() => run(() => updateDoc(ref(item.id), { note }))}>Update note from form</button>
        {/* Delete this document from Firestore. */}
        <button disabled={busy} onClick={() => run(() => deleteDoc(ref(item.id)))}>Remove</button>
      </div>
    </article>)}</div>
  </div>;
}
```

</details>

### 2. Connect it to the account

**VS Code: Replace `app/account/page.js`**

Explorer > app > account > `page.js`. Replace the Mission 5 code with the full code below. Save.

<details>
<summary>Full commented code: app/account/page.js</summary>


```jsx
'use client';
import { useEffect, useState } from 'react';
import { GoogleAuthProvider, signInWithPopup, onAuthStateChanged, signOut } from 'firebase/auth';
import { getFirebase } from '@/firebase';
import Favourites from '@/components/Favourites';

export default function Account() {
  // A null user means no signed-in customer has been detected yet.
  const [user, setUser] = useState(null);
  // Wait for Firebase to finish checking the sign-in state.
  const [ready, setReady] = useState(false);
  // Keep a message on screen so we can see loading, success or errors.
  const [status, setStatus] = useState('');
  // Run this after the component appears. Return a listener cleanup when applicable.
  useEffect(() => {
    try {
      const { auth } = getFirebase();
      // Listen for login and logout. Return the unsubscribe function.
      return onAuthStateChanged(auth, current => {
        // Store the current user and mark the authentication check as complete.
        setUser(current); setReady(true);
      }, error => setStatus(error.message));
    } catch (error) { setStatus(error.message); }
  }, []);
  // Run when the customer clicks Sign in with Google.
  async function login() {
    try {
      setStatus('');
      // Ask Google to verify the customer through Firebase Authentication.
      await signInWithPopup(getFirebase().auth, new GoogleAuthProvider());
    } catch (error) { setStatus(error.message); }
  }
  // Sign out of this browser client.
  async function logout() {
    try { await signOut(getFirebase().auth); setStatus('Signed out'); }
    catch (error) { setStatus(error.message); }
  }
  // Render the interface using the current React state.
  return <section className="card">
    <h1>My Account</h1><p role="status">{status}</p>
    {!ready ? <p>{status ? 'Authentication unavailable. Check the error above.' : 'Checking sign-in...'}</p> : user ? <>
      <p>Welcome, {user.displayName || 'customer'}</p>
      <button onClick={logout}>Sign out</button>
      {/* Pass the verified client user UID to the favourites component. */}
      <Favourites key={user.uid} uid={user.uid} />
    </> : <button onClick={login}>Sign in with Google</button>}
  </section>;
}
```

</details>

The account passes `user.uid` to the component. Each user gets a separate path: `users/{uid}/favourites/{id}`. Firestore rules check the UID independently of the interface.

### 3. Perform all four operations

1. Sign in on [My Account](http://localhost:3000/account). Select Chicken Wrap. Type `Extra spicy`. Click Save favourite.
2. In Firebase Data open `users` > your UID > `favourites` > generated document ID. Check the name and note. The parent UID document may appear italic or nonexistent because only the subcollection was written. This is normal.
3. Type `No onions` in the note input. On the saved card click Update note from form. Check the updated note in Firestore.
4. Click Remove on the saved card. Verify the document disappears.
5. Save a different meal, refresh the browser and verify it remains.

| CRUD | Function | Action |
|---|---|---|
| Create | `setDoc()` | Save at a generated ID |
| Read | `onSnapshot()` | Listen to saved meals |
| Update | `updateDoc()` | Change note |
| Delete | `deleteDoc()` | Remove document |

**Checkpoint:** Show all four operations to your partner. Meal choices are fixed sample data; optional extension: populate them from publicMenu. No actual orders or payments.

## Mission 7: Secure the data (15 min)

**Think:** Your student ID proves who you are (authentication). It does not give you access to the university server room (authorisation).

### 1. Check the interface

Sign out. Cloud Menu remains visible; favourites disappear. Sign in again and check your saved item.

### 2. Test the rules

Open Firebase > Firestore > Rules > Rules playground, if available. Select the operation and document path. Toggle authentication and enter a UID when needed. Click Run for each case. These are simulations, not real writes.

| Operation and path | Identity | Expected |
|---|---|---|
| get `/publicMenu/wrap` | Guest | Allow |
| create `/publicMenu/test` | Guest | Deny |
| get `/users/YOUR_UID/favourites/example` | Guest | Deny |
| get `/users/YOUR_UID/favourites/example` | Your UID | Allow |
| get `/users/YOUR_UID/favourites/example` | Different fictional UID | Deny |

Replace YOUR_UID with your actual Firebase UID. For create, enter sample fields if the playground requests data. If unavailable, predict results from the rules and explain them to the lecturer; optionally test with a second authorised account in a separate browser profile on your own project.

`request.auth != null` checks sign-in. `request.auth.uid == uid` checks ownership. Field validation checks name and note. All other paths are denied. Never use `allow read, write: if true`.

### 3. Middleware recap

Explorer > root `proxy.js`. Find `NextResponse.next()` and `NextResponse.redirect()`. Your original file has TODOs for rewrite and other routing tasks. Keep your previous changes. Proxy handles Next.js requests; Firestore rules handle direct Firebase SDK requests. The membership cookie is not authentication. Next.js private APIs need separate server-side token verification and authorisation.

**Checkpoint:** Explain why hiding a button is not security. Show a denied rule simulation if available.

## Stuck? Try this

| Problem | Fix |
|---|---|
| Module not found: firebase | Run `npm install firebase` in the folder with package.json |
| Fill in .env.local | Check four values, save, restart Next.js |
| Missing or insufficient permissions | Check project ID, default database, collection spelling, published rules and signed-in UID |
| Empty menu | Check publicMenu and field names |
| auth/unauthorized-domain | Add localhost in Authentication settings |
| auth/operation-not-allowed | Enable Google provider |
| Popup blocked / account policy | Allow popup if permitted; otherwise pair with lecturer. Do not bypass university restrictions |
| Port 3000 busy | Stop previous server or use the printed port |
| Firebase unavailable | Use /menu and inspect code; observe lecturer demo. Offline work is not proof of cloud connectivity |

## Finish: show your work

- [ ] Three cloud meals and a changed price
- [ ] Live stock update in two tabs
- [ ] Google user in Authentication (hide personal details)
- [ ] Saved favourite in Firestore
- [ ] Updated and deleted favourite
- [ ] Denied rules simulation or explanation if unavailable

Keep `.env.local` out of Git. Hide personal details in screenshots. Your original `.gitignore` already excludes `.env*`.

Official guides: [Firestore quickstart](https://firebase.google.com/docs/firestore/quickstart), [Google sign-in](https://firebase.google.com/docs/auth/web/google-signin), [security rules](https://firebase.google.com/docs/firestore/security/get-started), [Next.js Proxy](https://nextjs.org/docs/app/api-reference/file-conventions/proxy).
