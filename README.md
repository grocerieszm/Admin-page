# Grocerie admin panel (separate website)

A standalone website for the owner only. It has its own files, its own hosting address and its own sign-in. It shares only the Firebase database with the Grocerie store.

Without Firebase settings it runs in demo mode with sample products saved in the browser.

## Set up Firebase (once, about 15 minutes)
1. In the Firebase console, create a project.
2. **Build > Firestore Database**: create a database (production mode).
3. **Build > Authentication > Sign-in method**: enable **Anonymous** (shoppers' likes) and **Email/Password** (you).
4. **Authentication > Users > Add user**: create your admin account first, so nobody else can register that email.
5. Open `firestore.rules`, replace `YOUR_ADMIN_EMAIL@example.com` with that email, and paste the file into **Firestore > Rules**, then publish.
6. **Project settings > Your apps > Web app**: register an app and copy its settings into `firebase-config.js` (here and in the store package).

## Host the admin site
Create a separate Hosting site (for example `grocerie-admin`) and run in this folder:

```
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy
```

Open the site, sign in, press **Load sample products** or add your own. Keep the address private.

## What it does
Add, edit and delete products; mark sold out or hidden; see likes per product, the total and the most liked.
