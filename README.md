# Grocerie admin panel (separate website)

A standalone website for the owner only. It has its own files, its own hosting address and its own sign-in. It shares only the Firebase database with the Grocerie store.

Without Firebase settings it runs in demo mode with sample products saved in the browser.

## Set up Firebase (once, about 15 minutes)
1. In the Firebase console, create a project.
2. **Build > Firestore Database**: create a database (production mode).
3. **Build > Authentication > Sign-in method**: enable **Anonymous** (shoppers' likes) and **Email/Password** (you, and also your customers: the store now has Sign up and Sign in pages that use it).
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

## Customer accounts
Customers create accounts on the store. Their name, phone and email are saved in the `customers` collection, readable only by that customer. Anyone who signs in to the admin address with a customer account can open the page but cannot change anything: only the email listed in `firestore.rules` is allowed to edit products.

## What it does
Add, edit and delete products; mark sold out or hidden; see likes per product, the total and the most liked.

## Update: Orders, Users, Revenue

- Orders tab: new orders arrive live. "Order completed" adds that order's service fee to today's revenue on the graph.
- Users tab: name, phone, email of every customer who signed up.
- Revenue tab: line graph, plus "Post revenue" to add or change a day's amount.
- Upload only `index.html` to GitHub. Keep your own `firebase-config.js`, and publish the new `firestore.rules`.
