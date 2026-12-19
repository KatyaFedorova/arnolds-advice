# Benny Workout Monster — setup

A native iOS workout logger. Saves to the phone first, then pushes each workout as
a JSON file to a private GitHub repo you own.

Three things to do, in order. Budget 20–30 minutes the first time.

---

## 1. Make the data repo (3 min)

1. On github.com, **New repository** → name it `workout-log`, **Private** → Create.
   Keep it private: it holds session notes and Apple Health body measurements.
   The app's code lives in its own public repo; the data does not.
2. Make a fine-grained token: **Settings → Developer settings → Personal access tokens →
   Fine-grained tokens → Generate new token**.
   - Repository access: **Only select repositories** → `workout-log`
   - Permissions → Repository permissions → **Contents: Read and write**
   - Expiration: whatever you're comfortable with (a year is fine for a private repo)
3. Copy the token. You'll paste it into the app once, and it goes straight into the
   iOS Keychain — it is never written into the project's files.

### Seed it with your Hevy history

The 303 sessions converted from the Hevy export (Sept 2024 to 12 Nov 2026) are
already in the private `workout-log` repo. They're kept out of this public repo.
To seed a fresh data repo from a `seed/` folder of JSON files:

```bash
cd seed
git init -b main
git add .
git commit -m "Hevy history"
git remote add origin https://github.com/<you>/workout-log.git
git push -u origin main
```

The app pulls these on first run, so **Previous** is filled in from day one.

---

## 2. Build the app

`SideBySide.xcodeproj` is already here — **just double-click it**. No XcodeGen, no
creating a project by hand. (`project.yml` is only a fallback: if Xcode ever refuses to
open the project, `brew install xcodegen && xcodegen generate` rebuilds it from scratch.)

Then:

1. Select the project in the navigator → target **SideBySide** → **Signing & Capabilities**
2. **Team**: pick your Apple Developer account from the dropdown. That's the one step
   nothing else can do for you.
   Bundle id is `com.katfedorova.sidebyside` — change it if Xcode says it's taken.
3. Minimum deployment is already iOS 17.0, accent colour and the display name are set,
   and `ITSAppUsesNonExemptEncryption` is set to NO so TestFlight stops asking about
   export compliance on every upload.

### To your phone over a cable

Plug in the iPhone, pick it as the run destination, press **⌘R**. First run only:
on the phone, **Settings → General → VPN & Device Management** → trust your certificate.

### To your phone via TestFlight (better)

No cable, and the build lasts 90 days instead of 7.

1. In App Store Connect: **Apps → + → New App**. Platform iOS, pick the bundle id
   `com.katfedorova.sidebyside`, give it a name and SKU.
2. In Xcode: set the run destination to **Any iOS Device (arm64)**, then
   **Product → Archive**.
3. When the Organizer opens: **Distribute App → TestFlight Internal Only → Upload**.
4. Processing takes 5–15 minutes. Then open **TestFlight** on your phone and install.

To ship an update later, bump the build number and archive again.

---

## 3. Connect it (1 min)

Open the app → gear icon → paste the token (the repo is built in) →
**Save and test connection**. It should say *Connected to …(private)*.

Then tap **Pull anything missing** to bring down the Hevy history.

---

## How it behaves

- **Saves on every keystroke**, to the phone. No save button, nothing to lose.
- **Pushes to GitHub** two seconds after you stop typing, and again when you hit Finish.
  If you're offline it keeps the local copy and catches up — use **Push everything** later.
- **One row per set** by default. Unilateral lifts have a **Split L / R** chip; tap it
  only on a day where the sides actually differ. Toggling back keeps the left value.
- **Session notes** are a timestamped log. Each one saves the moment you send it,
  newest at the top.
- **Export** JSON or CSV from the home screen, any time.

## Where your data lives

`workouts/<date>-<day>.json` in your repo. One file per session. Plain JSON, no lock-in —
any tool, any AI, any language reads it. Claude reads the repo directly for the morning
review; nothing is stored on Anthropic's side.

## Things worth knowing

- The token is in the Keychain, not in the code — but anyone with your unlocked phone
  can read it from Settings. Treat it like any password. Public repo or not, that token
  is what lets someone *write* to your log.
- Imported Hevy sets are recorded as "both sides", because Hevy had no side field.
  Your real left/right history starts with the first session you log here.
