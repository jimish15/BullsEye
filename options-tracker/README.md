# BullsEye

BullsEye is a phone app for logging options trades, daily P&L, your balance and a yearly goal.
Everyone who opens it gets their own empty tracker. Data is saved only on that person's phone.

## Put it on GitHub Pages (one time, about 5 minutes)

1. Sign in at github.com (or make a free account).
2. Tap **+** (top right) → **New repository**.
   - Name: `bullseye`
   - Choose **Public** (GitHub Pages is free for public repositories; only the app's code is public, never anyone's trades).
   - Tap **Create repository**.
3. On the new repository page, tap **uploading an existing file** (or **Add file → Upload files**).
4. Upload all 10 files from this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`
   and the 5 PNG icon files. On an iPhone, unzip the download in the Files app first, then select all 10
   files in the upload picker.
5. Tap **Commit changes**.
6. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**,
   Branch to **main** and folder to **/ (root)**, then **Save**.
7. Wait a minute or two. Your link appears at the top of that page:
   `https://YOUR-USERNAME.github.io/bullseye/`

## Install it on your iPhone

1. Open your link in **Safari**.
2. Tap the **Share** button (square with an arrow).
3. Tap **Add to Home Screen**, keep the name **BullsEye** (or change it), tap **Add**.

The app icon appears on your Home Screen and opens full screen.
Always open the app from that icon: Safari and the Home Screen app keep separate data.

## Backups

Your trades live only on your phone. Deleting the app icon or clearing Safari data erases them.
In the **Daily log** tab, scroll to **Backup**:

- **Save backup file**: choose **Save to Files** (iCloud Drive is a good spot).
- **Restore from file**: pick a backup to load it on a new phone or after a reset.

## Updating the app

Upload the changed files to the same repository (replace the old ones). The app picks up the new version
the next time it opens with internet. Saved data is not touched.
If an update doesn't show, close the app fully and open it again.

## Sharing

Send your GitHub Pages link to anyone. They follow the same "Install it on your iPhone" steps
and get their own empty tracker.
