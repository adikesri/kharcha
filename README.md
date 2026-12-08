# Kharcha – personal expense tracker

A small installable web app (PWA). No build step: the repo is the app.

- Add expenses into buckets (categories), edit or delete them
- Dashboard: This week / This month / Last 7 days, spend by bucket, day by day
- Logging streak with milestones
- Start-of-day and end-of-day prompts
- Works offline; syncs to a file (`kharcha-data.json`) in your Google Drive
- Layout adapts to a folded (single column) and unfolded (two pane) Galaxy Z Fold

## 1. Deploy with GitHub Pages (about 3 minutes)

1. On github.com create a new **public** repository, e.g. `kharcha`.
2. Upload every file from this folder to it (Add file → Upload files → Commit).
   Include `.nojekyll` if your file picker shows it; the app works without it too.
3. Repository **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*,
   Branch = `main`, folder = `/ (root)` → Save.
4. After a minute the app is live at `https://<your-username>.github.io/kharcha/`.

## 2. Install on the phone

Open the link in Chrome on the Fold → menu (⋮) → **Add to Home screen → Install**.
It then opens full screen like any app, on both the cover and the inner screen.

## 3. Connect your Google account (one time, about 5 minutes)

Google only lets an app write to your Drive if it has its own "Client ID". It is free.

1. Go to https://console.cloud.google.com → create a project (any name).
2. **APIs & Services → Library** → search **Google Drive API** → Enable.
3. **APIs & Services → OAuth consent screen**: User type *External*, fill app name and your email,
   and add your own Gmail address under **Test users** (or press *Publish app*).
4. **APIs & Services → Credentials → Create credentials → OAuth client ID**:
   Application type *Web application*; under **Authorised JavaScript origins** add
   `https://<your-username>.github.io` (no trailing slash, no `/kharcha`).
5. Copy the Client ID (ends in `.apps.googleusercontent.com`).
6. In the app: ⚙ → **Google Drive sync** → paste the Client ID → **Connect & sync** → choose your account.

The app asks only for the `drive.file` permission: it can see just the one file it creates,
nothing else in your Drive. Google sign-ins last about an hour, so when the cloud pill in the
header says **Tap to sync**, tap it once; everything is saved on the phone in the meantime.

## 4. Reminders

- The app prompts you when you open it after your start-of-day and end-of-day times (⚙ to change).
- For a nudge when the app is closed, tap **＋ Morning reminder** and **＋ Evening reminder** in ⚙.
  Each adds a daily repeating Google Calendar event with a link back to the app.

## Updating

Replace files in the repository; the phone picks up the new version the next time it is opened online.
If you change `index.html`, also bump `CACHE` in `sw.js` (e.g. `kharcha-v2`).
