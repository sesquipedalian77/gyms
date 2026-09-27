# 🏋️ Gains Log — GitHub Pages + Firebase edition

Same app as before, but wired to your own free Firebase database instead of Claude's runtime, so it works fully hosted on GitHub Pages. Free tier, no credit card required for this scale of use.

## 1. Create a Firebase project (~5 min)
1. Go to https://console.firebase.google.com and sign in with any Google account.
2. Click **Add project**, name it (e.g. `gains-log`), you can disable Google Analytics, then **Create project**.

## 2. Add a Web App and get your config
1. On the project overview page, click the **`</>`** (web) icon.
2. Give it a nickname (e.g. `gains-log-web`) and click **Register app**.
3. Firebase shows a `firebaseConfig` object with your keys — copy it.
4. Open `index.html`, find the `firebaseConfig` block near the top of the `<script>`, and paste your real values in, replacing the `"PASTE_YOUR_..."` placeholders.

## 3. Turn on Firestore (the database)
1. In the left sidebar: **Build → Firestore Database → Create database**.
2. Choose a region close to you, and start in **test mode** (we'll fix the rules next).
3. Once created, go to the **Rules** tab and replace the contents with what's in `firestore.rules` in this folder, then **Publish**. (Test-mode rules expire after 30 days — this keeps it working indefinitely.)

## 4. Put it on GitHub
1. Create a new **public** repo on GitHub (e.g. `gains-log`).
2. Upload `index.html` and `README.md` (Add file → Upload files → Commit).
3. Settings → Pages → Source: **Deploy from a branch**, branch **main**, folder **/ (root)** → Save.
4. Wait ~30–60 seconds, then your live URL appears at the top of that Pages settings screen, like `https://yourusername.github.io/gains-log/`.

## 5. Use it
Open that URL on both your and Bia's phones and "Add to Home Screen." Since it's the same Firebase database, entries logged on either phone sync to both.

## Notes
- **Cost:** Firestore's free "Spark" tier includes 50k reads / 20k writes per day and 1 GiB storage — far more than two people logging workouts will ever use.
- **Security:** the rules above allow anyone who has your `firebaseConfig` (which is visible in your public GitHub repo) to read/write the database. That's an acceptable trade-off for a private gym log between two people, but never store anything sensitive in it. If you want it locked down further later, Firebase Authentication can restrict writes to signed-in users — just ask and I can wire that in.
- Editing/deleting a logged entry, favorites, lbs/kg, everything else works exactly the same as before.
