ORAM BROTHER'S CHOWMIN — ORDERS DASHBOARD SETUP

ZIP CONTENTS
1. index.html — customer app; saves each new checkout to Firestore and then opens WhatsApp.
2. owner.html — owner login, delivery/menu controls, live Orders list, Accept, Reject, Complete.
3. FIRESTORE_RULES_ORDERS.txt — Firestore security rules for the owner and customer order flow.

SETUP STEPS
1. Make a backup of the current GitHub repository files.
2. In the repository root, replace the existing index.html with this ZIP's index.html. Keep the existing image files, manifest.webmanifest, and sw.js in place.
3. Replace the existing owner.html with this ZIP's owner.html.
4. Open FIRESTORE_RULES_ORDERS.txt. Copy the rules code (starting at rules_version) into Firebase Console > Firestore Database > Rules, then click Publish. Do not paste the explanatory first line if the console flags it; paste the rules_version block.
5. Confirm Firebase Authentication has the owner account buduloram@gmail.com. Never share the password.
6. Wait for GitHub Pages to deploy. Open the customer site and place one small test order using Cash on Delivery.
7. Open the owner page at https://buduloram-bit.github.io/oram-brothers-chowmin/owner.html and log in. The test order should appear in Orders. Test Accept, then Complete.

IMPORTANT
- The customer checkout currently supports Cash on Delivery only. UPI is not enabled by this update.
- Public customer order creation is enabled; only the owner email above can read/update/delete orders.
- Firestore rules do not prevent all spam/fake public submissions. For a production shop system, enable Firebase App Check and consider server-side validation/rate limiting.
- Keep your existing image assets, manifest, and service worker.
