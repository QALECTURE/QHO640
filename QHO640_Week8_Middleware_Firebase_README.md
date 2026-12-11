# QHO640 – Week 8 | CampusBites Middleware & Firebase

**60-minute lab after setup.** Build four Proxy behaviours, then connect a public menu to Firestore. No payment details or real customer data.

| Mission | Minutes | Build |
|---|---:|---|
| 1 | 8 | Matcher and redirect |
| 2 | 7 | Rewrite |
| 3 | 10 | Cookie-based routing |
| 4 | 10 | Response headers and API inspection |
| 5 | 20 | Firebase connection and live menu |
| 6 | 5 | Final challenge |

## 0. Setup (before class)

Extract the ZIP. In VS Code select **File > Open Folder > campusbites-week8** (the folder containing `package.json`). Open **Terminal > New Terminal**.

```bash
node -v
npm -v
npm install
npm run dev -- --hostname 127.0.0.1
```

Use Node.js 22 or 24 LTS. Open http://localhost:3000/request-lab. Keep Terminal 1 running; open Terminal 2 for tests. If the server chooses another port, substitute it throughout. Windows PowerShell users: use `curl.exe` instead of `curl`.

The starter already contains the menu, basket, API, membership button and request lab. You will edit only these files:

```text
campusbites-week8/
├── proxy.js                 EDIT (missions 1–4)
├── app/
│   ├── request-lab/page.js   supplied test links
│   ├── student-deals/page.js supplied dummy page
│   └── cloud-menu/page.js    REPLACE (mission 5)
├── lib/
│   └── firebase.js          CREATE (mission 5)
├── .env.local               CREATE (mission 5)
├── firestore.rules          supplied rules
└── package.json
```

Use VS Code Explorer to create files. Save after every edit. Do not paste JavaScript into Terminal. Do not copy the Markdown backticks.

## Mission 1 – Redirect an old address

A restaurant has moved its menu. Customers using the old address must reach the new one.

1. Open http://localhost:3000/old-menu. Expect 404 before the change.
2. Open **`proxy.js`** in the project root. Next.js 16 calls middleware **Proxy**. Do not create `middleware.js` as well.
3. Replace the `// TODO 1` comment with:

```js
if (path === "/old-menu") {
  return NextResponse.redirect(new URL("/menu", request.url));
}
```

4. At the bottom of the same file replace the entire `export const config` block with:

```js
export const config = {
  matcher: ["/offers/:path*", "/old-menu", "/special", "/student-deals", "/menu", "/api/menu"]
};
```

5. Save. Test in Terminal 2:

```bash
curl -i http://localhost:3000/old-menu
```

Expected: `307` and a `Location` header pointing to `/menu`. Open the URL in the browser: the address changes to `/menu`.

**Learn:** `matcher` selects requests; `redirect` tells the browser to make another request.

## Mission 2 – Rewrite without changing the address

A promotional address should display the normal menu without changing the visible URL.

In **`proxy.js`**, replace `// TODO 2` with:

```js
if (path === "/special") {
  return NextResponse.rewrite(new URL("/menu", request.url));
}
```

Open http://localhost:3000/special. Expected: menu content, address remains `/special`.

```bash
curl -i http://localhost:3000/special
```

Expected: `200`, not a redirect. In DevTools > Network, compare `/old-menu` with `/special`. Enable Preserve log first.

**Learn:** redirect changes the browser URL; rewrite changes the internal destination.

## Mission 3 – Check a cookie

Only demo members should be routed to the student deals page. The page contains no private information.

1. Open `/student-deals` in a private browser window. It works before the change.
2. In **`proxy.js`**, replace `// TODO 3` with:

```js
if (path === "/student-deals" && !member) {
  return NextResponse.redirect(new URL("/join", request.url));
}
```

3. Visit http://localhost:3000/student-deals again. Expected: `/join`.
4. Click **Enable demo membership**. The existing API sets a cookie and opens `/offers`.
5. In the same window visit `/student-deals` again. Expected: deals page.
6. Test in Terminal 2:

```bash
curl -i http://localhost:3000/student-deals
curl -i -b "campusbites_member=yes" http://localhost:3000/student-deals
```

Expected: 307, then 200. The second command demonstrates that a client can supply the cookie itself. **This is routing, not secure authentication.** Never protect private data with this flag. Real applications verify trusted sessions and permissions at the backend.

## Mission 4 – Add a response header

Companies attach metadata to requests and responses for debugging and observability.

In **`proxy.js`**, replace `// TODO 4` with:

```js
response.headers.set("x-campusbites-proxy", "passed");
```

Save. Run:

```bash
curl -i http://localhost:3000/api/menu
curl -i http://localhost:3000/api/order
```

Expected: `/api/menu` returns JSON and `x-campusbites-proxy: passed`. `/api/order` is POST-only, so GET returns 405 and should not contain this custom header (not matched).

Open DevTools > Network > select `/api/menu` > Headers > Response Headers. Find the custom header. It is attached only to the continuing response in this example, not the early redirect/rewrite responses.

**Checkpoint:** `/menu` remains public, `/offers` still works for demo members, and the four new behaviours work. No Firebase needed yet.

## Mission 5 – Connect Firebase and display a live cloud menu

Firestore stores collections of documents. We will publish only fictional public menu data, not orders or customer records. Firebase Auth is not required for this public-read exercise.

### A. Prepare Firebase

1. Stop Terminal 1 with Ctrl+C. Run `npm install firebase`.
2. Open https://console.firebase.google.com/ and create a dedicated project on the Spark plan. Disable Analytics if not needed. Do not enable billing.
3. Register a web app (the `</>` icon). Copy the web SDK configuration.
4. Open Firestore Database > Create database > Standard edition > production/locked mode. Select an appropriate region. If unavailable without billing, use the fallback below.
5. Open Firestore > Rules. Copy the supplied **`firestore.rules`** contents and click Publish. Use a dedicated empty project, not a shared production database.

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /publicMenu/{id} {
      allow read: if true;
      allow write: if false;
    }
  }
}
```

Only this collection is publicly readable; all client writes and other collections are denied. The console is privileged. Never store private data in `publicMenu`.

6. Firestore > Data > Start collection. Collection ID: `publicMenu`. Document ID: `wrap`. Add these fields:

| Field | Type | Value |
|---|---|---|
| name | string | Chicken Wrap |
| pricePence | number | 550 |
| available | boolean | true |

Add a second document `coffee` with name `Iced Coffee`, pricePence `320`, available `true`.

### B. Connect the existing application

Create **`.env.local`** beside `package.json`. Copy the following and replace values with your web configuration (no quotes required):

```dotenv
NEXT_PUBLIC_FIREBASE_API_KEY=YOUR_API_KEY
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
NEXT_PUBLIC_FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
NEXT_PUBLIC_FIREBASE_APP_ID=YOUR_APP_ID
```

These web settings are public configuration, not Admin credentials. Never place service-account keys in client code.

Create **`lib/firebase.js`**:

```js
import { initializeApp, getApps, getApp } from "firebase/app";
import { getFirestore } from "firebase/firestore";

export function getDb() {
  const config = {
    apiKey: process.env.NEXT_PUBLIC_FIREBASE_API_KEY,
    authDomain: process.env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN,
    projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
    appId: process.env.NEXT_PUBLIC_FIREBASE_APP_ID
  };
  if (!config.apiKey || !config.projectId || !config.appId ||
      Object.values(config).some(v => v?.startsWith("YOUR_"))) {
    throw new Error("Check .env.local and restart Next.js");
  }
  const app = getApps().length ? getApp() : initializeApp(config);
  return getFirestore(app);
}
```

### C. Display the data

Open **`app/cloud-menu/page.js`**. Replace the entire file:

```jsx
"use client";
import { useEffect, useState } from "react";
import { collection, onSnapshot } from "firebase/firestore";
import { getDb } from "../../lib/firebase";

export default function CloudMenu() {
  const [meals, setMeals] = useState([]);
  const [message, setMessage] = useState("Connecting to Firestore...");

  useEffect(() => {
    try {
      return onSnapshot(collection(getDb(), "publicMenu"), snapshot => {
        setMeals(snapshot.docs.map(d => ({ ...d.data(), id: d.id })));
        setMessage(snapshot.empty ? "No meals found" : "Live menu connected");
      }, error => setMessage(error.code));
    } catch (error) {
      setMessage(error.message);
    }
  }, []);

  return (
    <section>
      <h1>Live cloud menu</h1>
      <p role="status">{message}</p>
      <div className="grid">
        {meals.map(meal => (
          <article className="card" key={meal.id}>
            <h3>{meal.name}</h3>
            <p>£{(meal.pricePence / 100).toFixed(2)}</p>
            <p>{meal.available ? "Available" : "Sold out"}</p>
          </article>
        ))}
      </div>
    </section>
  );
}
```

Restart Terminal 1:

```bash
npm run dev -- --hostname 127.0.0.1
```

Open http://localhost:3000/cloud-menu (already linked in navigation). Expect two meals. In Firebase Console change `wrap.available` to `false`. The page should display **Sold out** without refreshing.

| Code | Purpose |
|---|---|
| `getDb()` | Connect to Firestore |
| `collection()` | Select the public menu |
| `onSnapshot()` | Receive live results and changes |
| `setMeals()` | Update React state |
| `return onSnapshot(...)` | Unsubscribe when the component unmounts |

The existing `/menu` and basket still use local data. The new cloud menu is a separate read-only feature integrated into the same application, not a replacement checkout.

**Fallback:** If Firebase account creation is restricted, do not bypass it. Complete missions 1–4, open the existing `week8-lecture.html` directly in the browser for the Firestore simulation, and use the lecturer's live demonstration. Record that Firebase was simulated, not connected. If npm installation is blocked, the HTML also contains request simulations.

## Mission 6 – Independent challenge

Add a new address `/lunch` that rewrites to `/menu`. Add it to `matcher`, implement its rule before `NextResponse.next()`, and test the URL stays `/lunch`. Add one fictional meal to Firestore and observe it appear automatically if connected.

## Final evidence

- [ ] `/old-menu`: 307 and changed URL
- [ ] `/special`: 200 and unchanged URL
- [ ] `/student-deals`: guest redirect, demo member allowed
- [ ] `/api/menu`: custom response header
- [ ] `/cloud-menu`: live data and stock change (or labelled simulation)
- [ ] `/lunch`: independent rewrite challenge

## Quick fixes

| Issue | Check |
|---|---|
| 404 after edit | Correct path, saved `proxy.js`, matcher includes URL |
| Always redirects | Use same browser after enabling demo membership |
| Missing header | Inspect response headers, not request headers |
| Firebase config error | `.env.local` beside package.json; restart Next.js |
| permission-denied | Publish supplied rules in correct dedicated project |
| Empty menu | Collection name `publicMenu`, field names and types |

References: [Next.js Proxy](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) · [Firestore quickstart](https://firebase.google.com/docs/firestore/quickstart) · [Firestore listeners](https://firebase.google.com/docs/firestore/query-data/listen).
