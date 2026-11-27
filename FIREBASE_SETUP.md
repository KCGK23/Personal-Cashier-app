# Firebase setup for the cashier

The cashier uses Firebase Authentication for staff sign-in and Cloud Firestore for completed sale logs. The app has no sign-up screen: accounts must be created by the project owner.

## 1. Connect the web app

The Manzil Cashier web app is registered in the `cashier-system-3dbf8` Firebase project, and its public web settings are already connected in `firebase-config.js`. In **Authentication → Settings → Authorized domains**, add `kcgk23.github.io` so sign-in works from the live GitHub Pages site. These are web client settings; do not use a service-account key.

## 2. Turn on sign-in and order history

- In **Authentication → Sign-in method**, enable **Email/Password**.
- In **Firestore Database**, create the database and publish the rules from `firestore.rules` in the **Rules** tab.
- In **Authentication → Users**, add only the cashier accounts the owner approves. Do not add a sign-up option to the cashier app.

## 3. Approve each cashier

For every account allowed to use the till, copy its UID from the Authentication Users list. In Firestore, create a document in the `cashiers` collection with that UID as the document ID and set `active` to the boolean `true`. Remove the document or set `active` to `false` to revoke access.

## What gets saved

Each completed cash sale is saved to `orders` with its order number, items and quantities, total, cash received, change due, timestamp, and cashier ID/email. The order log shows the 50 most recent sales. Only approved cashier accounts can read logs or save a sale. Cashiers cannot edit or delete saved orders through the app.
