# Space Dodge

**Play it here: https://p3t3rtr.github.io/space-dodge/**

Arcade survival game: steer your ship through an asteroid field, grab crystals, and survive the special events that hit every 15 seconds. There are seven of them: Luca, Victor, Matthias, Bert, Cedric, Vanessa and Rossi.

Everything is in one file, `index.html`. The online leaderboard (all time and today) uses Firebase's free plan, so scores are shared between every PC and phone that plays the game.

Without Firebase set up, the game still works, but each device only sees its own scores.

---

## 1. Set up the online leaderboard (Firebase, free, about 10 minutes)

1. Go to <https://console.firebase.google.com> and sign in with a Google account.
2. **Create a project**, for example `space-dodge`. You can switch Google Analytics off.
3. **Register a web app**: on the project overview, click the web icon `</>`. Give it a name and skip Firebase Hosting.
   Firebase shows you a `firebaseConfig` block. Keep it open, you need it in step 6.
4. **Turn on anonymous sign-in**: go to *Build → Authentication → Get started → Sign-in method*, choose **Anonymous** and enable it.
   Then open *Settings → Authorized domains* and add `YOUR-GITHUB-NAME.github.io`.
5. **Create the database**: go to *Build → Firestore Database → Create database*. Pick a location close to you (for example `europe-west1`) and start in **production mode**.
   Open the **Rules** tab, replace everything with the contents of `firestore.rules` from this repo, and click **Publish**.
6. **Paste your config** into `index.html`. Search for `FIREBASE_CONFIG` near the bottom of the file and fill in the values from step 3:

   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "space-dodge-xxxx.firebaseapp.com",
     projectId: "space-dodge-xxxx",
     storageBucket: "space-dodge-xxxx.appspot.com",
     messagingSenderId: "1234567890",
     appId: "1:1234567890:web:abc123"
   };
   ```

   These values are meant to be public, so it's fine to commit them. The rules in `firestore.rules` are what protect the data: each player can only write their own score.

> Firebase sometimes renames menu items. If a step looks slightly different, look for the same feature under a similar name.

## 2. Put it on GitHub Pages

1. Create a new repository on GitHub, for example `space-dodge`.
2. Upload `index.html`, `README.md` and `firestore.rules` (*Add file → Upload files → Commit*).
3. Go to *Settings → Pages*. Under *Build and deployment*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the game is live at
   `https://YOUR-GITHUB-NAME.github.io/space-dodge/`
   Send that link to your friends.

## How the leaderboard works

- Each browser signs in anonymously and gets its own player id. Players pick a callsign in the panel next to the game.
- One entry per player holds their best score, today's best and how many runs they've played. There are tabs for **All time** and **Today**.
- The board updates live. If you play on two devices or browsers, you show up as two separate players.
- Your scores are also kept on your own device, so nothing is lost if you're offline.

## Changing the events

The events are listed near the top of the game script, in the `EVENTS` list. You can:
- change the text of any event,
- switch an event off with `on:false`.

Two extra events are already built in but switched off: booger comets and a disco ball swarm.
