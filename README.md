# My Blog — Vanilla JS + Firebase + AdSense

A minimal, production-ready blogging site you can deploy **free** with Firebase Hosting (gets a `*.web.app` domain) — no need to buy a domain.
- Google Sign-In (Firebase Authentication)
- Post storage in Firestore
- Simple Admin dashboard with email whitelist
- AdSense ad slots included (replace with your IDs)
- SEO basics: sitemap, robots.txt, meta tags
- Pure HTML/CSS/JS you can edit in VS Code

## 1) Prerequisites
- A Google account
- Node.js (for Firebase CLI) — optional but recommended

## 2) Create Firebase project
1. Go to https://console.firebase.google.com → **Add project**.
2. In **Build → Authentication**, enable **Google** provider.
3. In **Build → Firestore**, create a database (Production mode).
4. In **Project settings → Your apps (Web)**, **Register app** → copy the config and paste it into `js/firebase.js`.

### Firestore Security Rules (restrict writes to admins)
Replace the emails below with your own in `js/firebase.js`. Then in Firestore Rules set:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /posts/{docId} {
      allow read: if true;
      allow write: if request.auth != null &&
                   request.auth.token.email in ['you@example.com'];
    }
  }
}
```

(Use the same email(s) you put in `ADMIN_EMAIL_WHITELIST`.)

## 3) AdSense setup
1. Sign up at https://adsense.google.com and add your Firebase Hosting domain (e.g., `your-site.web.app`). 
2. Replace `ca-pub-XXXXXXXXXXXXXXXX` and ad slot IDs in `index.html` with your real values.
3. Ensure you have **Privacy Policy** page (provided) and your content meets AdSense policies.

## 4) Local preview
Open `index.html` directly, or use a simple server (e.g., VS Code Live Server) for local testing.

## 5) Deploy (no custom domain required)
### Option A — Firebase Hosting (recommended)
1. Install CLI: `npm i -g firebase-tools`
2. Login: `firebase login`
3. Init hosting in this folder: `firebase init hosting`
   - Use existing project you created
   - Set **public directory** to `.`
   - Configure as a single-page app? **No**
4. Deploy: `firebase deploy`
Your site will be live at `https://<your-project>.web.app`

### Option B — Netlify or Vercel
Just drag-and-drop this folder to Netlify, or push to GitHub and import into Vercel/Netlify.
(You still use Firebase for Auth/DB.)

## 6) Admin usage
- Visit `/admin.html` and sign in with a Google account whose email is in `ADMIN_EMAIL_WHITELIST`.
- Publish posts; they appear on the homepage.

## 7) Notes
- For images, paste a public URL into the Cover Image field. You can later add Firebase Storage for uploads.
- This is client-side; your Firebase API keys are public by design. Security relies on Firestore rules.
- Customize styles in `styles.css`.
