# QHO640 – Authentication & Authorisation Practical Lab

**Week 7 \| Contemporary Web Applications \| Duration: 2 hours \| Beginner level**

**Kali Linux + OWASP ZAP + Next.js + Firebase**

> Break it. Understand it. Secure it. Test it again.

## Learning objectives

By the end of this seminar you should be able to inspect HTTP requests, explain authentication versus authorisation, demonstrate salted password hashing, identify insecure registration and session handling, and add Firebase registration, login and logout to your existing CampusBites project.

| Part | Activity                                  | Time       |
|------|-------------------------------------------|------------|
| A    | Kali and ZAP security investigation       | 60 minutes |
| B    | Browser DevTools and Terminal alternative | Replaces A |
| C    | CampusBites authentication development    | 60 minutes |

**Safety:** Use only your own authorised local training environment and fictional accounts. Never test university systems, other students' applications or public websites. Never deploy a deliberately vulnerable application. Do not bypass installation restrictions. Do not use real passwords or include tokens in screenshots.

## Before you start

Ask your lecturer for these resources:

- `QHO640_Week6_Starter_Source.zip` (existing CampusBites application).
- `QHO640_Week7_Break_and_Learn.html` (offline interactive security simulator).
- CampusBites Security Playground, if supplied separately by your lecturer. **This proposed live vulnerable starter is not included or built yet.** If it is unavailable, use the HTML simulator for the security missions and the Week 6 app for HTTP inspection. The simulator is not a real Next.js server.

You need an approved Node.js 22 or 24 LTS installation, npm, a browser, a code editor and internet access for package installation and Firebase. If installation is restricted, ask your lecturer or work with a partner using an approved environment.

## Part A – Kali Linux and OWASP ZAP

### A1. Open Terminal and update Kali

Start your Kali virtual machine. Log in. Press `Ctrl + Alt + T` or open Terminal from the application menu. Type each command separately and press Enter. Wait for it to finish before continuing.

``` bash
cat /etc/os-release
```

This displays your Linux distribution. Check available disk space:

``` bash
df -h
```

Refresh package information:

``` bash
sudo apt update
```

`sudo` runs an authorised administrative command. When entering your password, characters may not appear. This is normal. A full upgrade is optional, only on your own authorised VM and if time permits:

``` bash
sudo apt upgrade -y
```

If permissions or network access fail, do not change university security settings; use Part B.

### A2. Check development tools

``` bash
node -v
npm -v
git --version
curl --version
```

If missing and permitted:

``` bash
sudo apt install -y nodejs npm git curl
```

Check Node again. Use Node 22 or 24 LTS for this lab. If the package version is unsuitable, use an approved installation on your usual development computer.

### A3. Install and open ZAP

``` bash
command -v zaproxy
```

If no path appears, and installation is allowed:

``` bash
sudo apt install -y zaproxy
```

``` bash
zaproxy
```

ZAP (Zed Attack Proxy) is like an authorised letter inspection desk between a browser and a server. It lets you examine requests and responses. If it fails to install or launch, use Part B. No automated scans are needed.

### A4. Start the local application

If your lecturer supplies the separate Security Playground, extract it and open its folder in Terminal. Otherwise extract the Week 6 starter and open `campusbites-week6` in VS Code (File \> Open Folder), then Terminal \> New Terminal.

``` bash
pwd
ls
npm install
npm run dev -- --hostname 127.0.0.1
```

Check that `package.json` is in the current directory before installing. Keep this terminal running. Open <http://127.0.0.1:3000> in the browser. If the server chooses another port, use the displayed local URL. Never expose the vulnerable playground to the network.

The Week 6 starter has `/menu`, `/api/menu`, `/lab`, `/dashboard` and `/offers`, but does not yet have the new login and registration routes. For the live playground only, the intended routes are `/register`, `/login`, `/account`, `/admin` and `/security-lab`.

### A5. Connect ZAP

1.  Open Quick Start \> Manual Explore.
2.  Enter `http://127.0.0.1:3000` and choose Firefox if available.
3.  Click Launch Browser. Visit the local application.
4.  Return to ZAP \> History. Select a request and inspect Request and Response.
5.  With the Week 6 starter, visit `/api/menu` to observe a real GET request and JSON response. Then open the supplied HTML simulator separately for the security missions below. If ZAP cannot capture local requests, use Part B.

## Security missions (A or B)

If the live playground is supplied, follow its lecturer-provided controls for vulnerable and corrected modes. Otherwise use the simulator: its six challenges are named Break the login, The hidden admin door, I am the administrator, Someone else's order, The password leak and Logout that doesn't work. Complete them in the displayed order because they unlock sequentially. The registration and enumeration examples below are discussion exercises when using the simulator; they are not live endpoints in the Week 6 starter.

### Mission 1 – What happens when you register? (8 minutes)

Imagine you want to order lunch from CampusBites. You must first create an account. In the live playground only, open `/register`, enter Alice, `alice@example.test`, `DemoPass123!` and click Register. Inspect the registration request in ZAP History or DevTools Network.

Example request (illustrative):

``` http
POST /api/register
Content-Type: application/json
```

``` json
{"name":"Alice","email":"alice@example.test","password":"DemoPass123!"}
```

| Term     | Meaning                         |
|----------|---------------------------------|
| POST     | Submit information              |
| Endpoint | Server address for an operation |
| JSON     | Structured data exchange format |
| Request  | What the browser sends          |
| Response | What the server returns         |
| 201      | Resource created                |

Without the playground, inspect the Week 6 `/lab` order request instead and compare it with the example above. Discuss why passwords should not appear in responses or logs. HTTPS protects credentials in transit in production; it does not replace secure storage.

### Mission 2 – The password leak (10 minutes)

A fictional stolen database backup contains readable passwords. Compare `{"password":"DemoPass123!"}` with `{"passwordHash":"$2b$12$..."}`. Hashing is not encryption: we verify a candidate rather than decrypt the hash.

Open a second terminal, outside your CampusBites folder. Run:

``` bash
mkdir password-lab
cd password-lab
npm init -y
npm install bcryptjs
```

Create `demo.cjs` in VS Code, or on Kali run `nano demo.cjs`. Paste:

``` javascript
const bcrypt = require("bcryptjs");
async function demo() {
  const password = "DemoPass123!";
  const hash1 = await bcrypt.hash(password, 12);
  const hash2 = await bcrypt.hash(password, 12);
  console.log("Hash 1:", hash1);
  console.log("Hash 2:", hash2);
  console.log("Correct password:", await bcrypt.compare(password, hash1));
  console.log("Wrong password:", await bcrypt.compare("wrong", hash1));
}
demo();
```

In Nano save with Ctrl+O, Enter, Ctrl+X. Run:

``` bash
node demo.cjs
```

Expected: two different `$2b$12$...` hashes, `Correct password: true`, `Wrong password: false`.

`require` imports the library; `hash` creates a salted hash; 12 is the cost factor; `await` waits for the operation; `compare` verifies the candidate. Random salts make identical passwords produce different stored hashes. Argon2id is generally preferred for new production systems; bcrypt is used here for a simple teaching exercise. If npm is blocked, use the simulator's password challenge instead.

### Mission 3 – The website talks too much (8 minutes)

In the live playground, compare a failed login for `alice@example.test` with a failed login for `unknown@example.test`, both using `WrongPassword`. Inspect the responses. Otherwise compare these illustrative responses:

| Vulnerable response | Improved response         |
|---------------------|---------------------------|
| Incorrect password  | Invalid email or password |
| User does not exist | Invalid email or password |

The improved responses both use HTTP 401. Revealing which account exists is called account enumeration. Generic errors, consistent timing and rate limiting help reduce this risk. Write down why different messages are dangerous.

### Mission 4 – Who decides your role? (8 minutes)

Imagine a customer walking into a restaurant wearing a homemade manager badge. Should they be allowed to change the menu prices?

Vulnerable Next.js example:

``` javascript
const body = await request.json();
await createUser({
  name: body.name, email: body.email,
  password: body.password, role: body.role
});
```

`request.json()` reads client-controlled data. The role must not come from the customer. In the simulator complete **I am the administrator** and compare the before/after results. The simulator demonstrates a forged role in an operation rather than actual registration.

Improved registration snippet:

``` javascript
await createUser({
  name: body.name, email: body.email,
  passwordHash: hashedPassword, role: "customer"
});
```

The server assigns the role. `createUser` and `hashedPassword` are illustrative helpers/values, not built-in Next.js functions. Real registration also needs validation, uniqueness constraints and abuse controls.

### Mission 5 – The invisible administrator door (8 minutes)

Hiding a staff-room sign does not lock the door. Similarly hiding an admin link in React does not protect an API. Use **The hidden admin door** in the simulator, or the designated admin test in the live playground. Compare guest, customer and administrator outcomes.

``` javascript
const user = await getSessionUser();
if (!user) {
  return Response.json({error: "Login required"}, {status: 401});
}
if (user.role !== "admin") {
  return Response.json({error: "Access denied"}, {status: 403});
}
// Only now return the authorised resource.
```

`getSessionUser()` is a helper that must validate a trusted session. Authentication asks who you are; authorisation asks what you may do.

| User          | Expected protected API response |
|---------------|---------------------------------|
| Guest         | 401                             |
| Customer      | 403                             |
| Administrator | 200                             |

Also complete the simulator's **Break the login** and **Someone else's order** challenges: browser flags are not identity proof, and a logged-in user must not access another customer's private order. A server-side lookup should constrain both order ID and authenticated owner ID.

### Mission 6 – Logout that does not work (8 minutes)

A hotel key card should stop working after checkout. Likewise an old server-side session must stop working after logout. Use the simulator's logout challenge to compare the old ticket before and after revocation. In the live playground inspect its fictional login and logout responses and follow the supplied session test.

| Cookie attribute | Meaning                                                                   |
|------------------|---------------------------------------------------------------------------|
| HttpOnly         | Prevents direct JavaScript reading                                        |
| Secure           | Restricts transmission to secure connections (localhost exceptions apply) |
| SameSite         | Helps reduce cross-site request forgery                                   |
| Max-Age          | Cookie lifetime                                                           |

Illustrative server-side logout:

``` javascript
await deleteSession(sessionId);
const jar = await cookies();
jar.delete("session");
```

The server must revoke its stored session and clear the cookie. `deleteSession` is a custom helper. Complete the simulator's final audit and export evidence. Do not include actual passwords or tokens in evidence.

## Part B – Alternative without ZAP

Complete this instead of Part A if ZAP is unavailable. Use your approved Windows, macOS or Linux development environment. Check `node -v` and `npm -v`, extract the Week 6 starter, open its folder in VS Code and run `npm install` followed by `npm run dev -- --hostname 127.0.0.1`. If Node is unavailable, use the HTML simulator and ask your lecturer for a supported environment for Part C.

1.  Open Chrome, Edge or Firefox at the local URL. Open DevTools using F12 or Ctrl+Shift+I (Windows/Linux), or Command+Option+I (macOS).
2.  Select Network, then Fetch/XHR. In Week 6 open `/lab` and use its API controls. If the separate playground exists, register and log in with fictional credentials instead.
3.  Select the request. Inspect Headers (method/status), Payload (submitted data), Response (returned data), and Cookies where available.
4.  Open Application \> Storage in Chrome/Edge or Storage in Firefox. Local Storage persists; Session Storage belongs to a tab session; cookies may accompany HTTP requests. None is automatically proof of identity.
5.  Open a second terminal and inspect the public menu API:

``` bash
curl -i http://127.0.0.1:3000/api/menu
```

On Windows PowerShell use `curl.exe -i http://127.0.0.1:3000/api/menu`. Expect HTTP 200 and JSON menu data. Adjust the port if necessary.

6.  Complete all the security missions above using the simulator or supplied playground. ZAP is not required for password hashing or Part C.

## Part C – Add authentication to your existing CampusBites project

### C1. Open your Week 6 project

Stop any other development server with Ctrl+C. Open your previous CampusBites folder (or extract the Week 6 starter). In VS Code select File \> Open Folder, then Terminal \> New Terminal. Run:

``` bash
npm install
npm run dev
```

Visit the displayed URL and check the menu works. Keep existing files and features.

| Existing file                   | Previous learning       |
|---------------------------------|-------------------------|
| `app/page.js`                   | Homepage                |
| `app/menu/page.js`              | Menu                    |
| `app/menu/[id]/page.js`         | Dynamic routes          |
| `app/api/menu/route.js`         | GET API                 |
| `app/api/order/route.js`        | POST API                |
| `app/api/member/route.js`       | Demo membership cookie  |
| `app/dashboard/layout.js`       | Nested layouts          |
| `app/dashboard/reports/page.js` | Nested routes           |
| `proxy.js`                      | Early request filtering |
| `components/MealExplorer.jsx`   | React Hooks             |

The Week 6 membership cookie is NOT authentication. Do not use it to protect sensitive information. Its existing Proxy matches `/offers`, not the new account route.

### C2. Save your work

If your project uses Git, check `git status`, commit your intended previous changes (never secrets), then run:

``` bash
git switch -c week7-authentication
```

Otherwise make a backup copy of the folder. Stop the server with Ctrl+C.

### C3. Install Firebase

``` bash
npm install firebase
```

Firebase is a managed identity service. It handles credential verification and password storage; your application still needs authorisation. Use an approved account and the free Spark plan within its limits; do not enable billing for this exercise.

### C4. Configure Firebase

1.  Open <https://console.firebase.google.com/> and create a project named `campusbites-auth` (the generated project ID must be unique).
2.  Analytics is optional; disable it for this lab. Register a Web app called CampusBites Web using the web icon.
3.  Copy the web configuration. Open Authentication \> Get started \> Sign-in method \> Email/Password, enable and save.
4.  Configure an appropriate password policy (minimum 12 characters for this exercise) and enable email enumeration protection if available. Use fictional accounts only. If local domain restrictions affect a sign-in flow, consult your lecturer; do not bypass organisational restrictions.

### C5. Create configuration files

In VS Code Explorer, right-click `lib`, select New File, name it `firebase.js`. Paste:

``` javascript
import { initializeApp, getApps, getApp } from "firebase/app";
import { getAuth } from "firebase/auth";
const firebaseConfig = {
  apiKey: process.env.NEXT_PUBLIC_FIREBASE_API_KEY,
  authDomain: process.env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN,
  projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
  appId: process.env.NEXT_PUBLIC_FIREBASE_APP_ID
};
const app = getApps().length ? getApp() : initializeApp(firebaseConfig);
export const auth = getAuth(app);
```

Create `.env.local` in the project root beside `package.json` (not inside `app`). Replace the placeholders with your web configuration:

``` env
NEXT_PUBLIC_FIREBASE_API_KEY=YOUR_API_KEY
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
NEXT_PUBLIC_FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
NEXT_PUBLIC_FIREBASE_APP_ID=YOUR_APP_ID
```

`initializeApp` connects to the project; `getApps` and `getApp` avoid duplicate initialisation; `getAuth` provides authentication; `process.env` reads configuration. Firebase web config is public client configuration, not an Admin credential. Never expose service account keys or commit `.env.local`. Check `.gitignore` includes `.env*` or `.env.local`.

### C6. Create registration

Right-click `app`, create folder `register`, then create `page.js` inside it. Paste the complete component:

``` jsx
"use client";
import { useState } from "react";
import { auth } from "@/lib/firebase";
import { createUserWithEmailAndPassword } from "firebase/auth";
export default function RegisterPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [message, setMessage] = useState("");
  async function register(event) {
    event.preventDefault();
    try {
      await createUserWithEmailAndPassword(auth, email, password);
      setMessage("Account created successfully!");
    } catch {
      setMessage("Registration failed. Check your details.");
    }
  }
  return (
    <section>
      <h1>Join CampusBites</h1>
      <form onSubmit={register}>
        <input type="email" placeholder="Email address" aria-label="Email address" value={email} onChange={e => setEmail(e.target.value)} required />
        <input type="password" placeholder="Password" aria-label="Password" value={password} onChange={e => setPassword(e.target.value)} minLength={12} required />
        <button type="submit">Create account</button>
      </form>
      <p role="status">{message}</p>
    </section>
  );
}
```

Save with Ctrl+S (Windows/Linux) or Command+S (Mac). Run `npm run dev`, visit `/register` and register `alice@example.test` with `DemoPass123!`. Check Firebase Authentication \> Users. Firebase normally signs in newly registered users automatically.

| Code                             | Explanation                           |
|----------------------------------|---------------------------------------|
| `"use client"`                   | Enables browser interaction and Hooks |
| `useState`                       | Stores form values and feedback       |
| `onChange`                       | Updates state when typing             |
| `onSubmit`                       | Runs the registration handler         |
| `preventDefault`                 | Stops a traditional form reload       |
| `await`                          | Waits for Firebase                    |
| `try/catch`                      | Handles success and failure           |
| `createUserWithEmailAndPassword` | Creates the managed identity          |

HTML `minLength` is only a client-side check; Firebase password policy must enforce the server-side requirement.

### C7. Create login

Create `app/login/page.js`:

``` jsx
"use client";
import { useState } from "react";
import { useRouter } from "next/navigation";
import { auth } from "@/lib/firebase";
import { signInWithEmailAndPassword } from "firebase/auth";
export default function LoginPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [message, setMessage] = useState("");
  const router = useRouter();
  async function login(event) {
    event.preventDefault();
    try {
      await signInWithEmailAndPassword(auth, email, password);
      router.push("/account");
    } catch {
      setMessage("Invalid email or password.");
    }
  }
  return (
    <section>
      <h1>CampusBites Login</h1>
      <form onSubmit={login}>
        <input type="email" placeholder="Email address" aria-label="Email address" value={email} onChange={e => setEmail(e.target.value)} required />
        <input type="password" placeholder="Password" aria-label="Password" value={password} onChange={e => setPassword(e.target.value)} required />
        <button type="submit">Login</button>
      </form>
      <p role="status">{message}</p>
    </section>
  );
}
```

`signInWithEmailAndPassword` verifies credentials through Firebase. `useRouter` provides Next.js navigation; `router.push` opens the account page. Create that page next before testing successful login. Generic errors avoid unnecessarily revealing account existence.

### C8. Create the account page and logout

Create `app/account/page.js`:

``` jsx
"use client";
import { useState, useEffect } from "react";
import { useRouter } from "next/navigation";
import { auth } from "@/lib/firebase";
import { onAuthStateChanged, signOut } from "firebase/auth";
export default function AccountPage() {
  const [user, setUser] = useState(null);
  const [message, setMessage] = useState("");
  const router = useRouter();
  useEffect(() => {
    const unsubscribe = onAuthStateChanged(auth, currentUser => {
      setUser(currentUser);
      if (!currentUser) router.replace("/login");
    });
    return unsubscribe;
  }, [router]);
  async function logout() {
    try {
      await signOut(auth);
      router.replace("/login");
    } catch {
      setMessage("Logout failed. Please try again.");
    }
  }
  if (!user) return <p>Checking authentication...</p>;
  return (
    <section>
      <h1>Welcome to CampusBites</h1>
      <p>Signed in as: {user.email}</p>
      <button onClick={logout}>Logout</button>
      <p role="status">{message}</p>
    </section>
  );
}
```

`useEffect` subscribes to authentication changes. `onAuthStateChanged` reports the current identity. Returning `unsubscribe` cleans up the listener. `signOut` clears Firebase client authentication; `router.replace` navigates without adding another history entry. Test correct login, logout and direct navigation to `/account` while signed out.

**Security boundary:** This page only displays the client's identity and redirects signed-out visitors. It does not protect server data or revoke every issued ID token. Do not put sensitive server information in this page until backend checks are implemented.

### C9. Add navigation

Open `app/layout.js`. The Week 6 starter already imports `Link`. Add these inside its existing `<nav>` without deleting the other links:

``` jsx
<Link href="/register">Register</Link>
<Link href="/login">Login</Link>
<Link href="/account">My Account</Link>
```

The root layout already contains `<main>`, so the new pages use `<section>` rather than nested main elements. Save. Restart the development server if needed, especially after changing `.env.local`.

### C10. Advanced challenge – Protect the actual backend (optional extension)

Install the server SDK only if proceeding with your lecturer:

``` bash
npm install firebase-admin
```

The client obtains an ID token using `await auth.currentUser.getIdToken()` after confirming a user exists. A protected API must verify the bearer token using a correctly configured server-only Firebase Admin instance:

``` javascript
const decodedToken = await adminAuth.verifyIdToken(idToken);
const userId = decodedToken.uid;
```

This is illustrative, not a complete implementation. Admin initialization, secure credentials, token extraction, error handling and server-side ownership checks are required. Return 401 for invalid identity and 403 (or appropriate 404) for forbidden resources. Never trust a client-supplied user ID or role. For sensitive operations consider revocation checks and appropriate session design. See <https://firebase.google.com/docs/auth/admin/verify-id-tokens>.

## Final student challenge – 1,000 XP

Self-assess each task (100 XP each). XP is not an automated grade.

- [ ] Register a fictional customer.
- [ ] Verify the customer in Firebase Console.
- [ ] Log in with valid credentials.
- [ ] Reject an incorrect password.
- [ ] Implement the account page.
- [ ] Redirect signed-out visitors to login.
- [ ] Implement logout.
- [ ] Improve the login and registration styling using existing CSS.
- [ ] Add password confirmation (another state variable and input; compare before registration).
- [ ] Explain why backend authorisation is still required.

## Final testing checklist

| Test                             | Expected result                                      |
|----------------------------------|------------------------------------------------------|
| New fictional email              | Account created                                      |
| Duplicate email                  | Registration rejected                                |
| Invalid email                    | Validation error                                     |
| Wrong password                   | Generic error                                        |
| Valid credentials                | Account displayed                                    |
| Signed-out visitor opens account | Redirect to login                                    |
| Logout                           | Returned to login                                    |
| Signed-out visitor opens menu    | Menu still works                                     |
| Protected backend without token  | Rejected only after backend extension is implemented |

Record expected and actual results. Capture screenshots of the UI and simulator evidence without passwords, tokens or service account credentials. Explain one vulnerability, its impact, its fix and how you tested the fix.

## Troubleshooting

| Problem                               | Action                                                                             |
|---------------------------------------|------------------------------------------------------------------------------------|
| npm cannot find package.json          | Open the extracted project folder, not its parent                                  |
| Node version too old                  | Use approved Node 22/24 LTS                                                        |
| ZAP installation denied               | Use Part B                                                                         |
| Port 3000 busy                        | Stop the other server or use the displayed port                                    |
| Firebase invalid API key              | Check `.env.local` values and restart Next.js                                      |
| Operation not allowed                 | Enable Email/Password in Firebase                                                  |
| Module not found                      | Check file names and run npm install firebase                                      |
| `@/lib/firebase` not resolved         | Check Week 6 jsconfig alias; otherwise use `../../lib/firebase` from the new pages |
| Account redirect                      | Confirm Firebase login succeeded                                                   |
| Firebase blocked by university policy | Ask lecturer for an approved environment; use simulator for theory                 |

## Timetable

| Minutes | Task                           |
|---------|--------------------------------|
| 0–10    | Setup and HTTP inspection      |
| 10–18   | Registration                   |
| 18–28   | Password hashing               |
| 28–36   | Enumeration                    |
| 36–44   | Roles                          |
| 44–52   | Access control                 |
| 52–60   | Sessions and recap             |
| 60–70   | CampusBites and Firebase setup |
| 70–85   | Registration                   |
| 85–100  | Login                          |
| 100–110 | Account and logout             |
| 110–120 | Testing and discussion         |

Timing assumes software is prepared; installations and extra simulator challenges may require more time. Finish remaining tasks independently if necessary.

## References and further learning

- [Next.js authentication guide](https://nextjs.org/docs/app/guides/authentication)
- [Firebase web password authentication](https://firebase.google.com/docs/auth/web/password-auth)
- [ZAP documentation](https://www.zaproxy.org/docs/)
- [OWASP password storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

**Remember:** Authentication establishes identity. Authorisation establishes permission. The browser asks; the server decides.

## Lecturer preparation note

This README adapts the supplied seminar plan to the existing Week 6 source. The separate vulnerable Next.js playground is not supplied; the existing HTML simulator is the fallback. The Firebase snippets have not been runtime-tested against a live Firebase project. The advanced backend section is a conceptual extension, not a complete production authentication system.
