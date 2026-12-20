# VolumeLift 4.4 - GitHub Pages web app

VolumeLift is a mobile-friendly workout volume tracker with per-exercise Graph buttons, 2/3/4-set prescription choices, dated D holds, progression and missed-target logging, and swapping complete workout days.

## Publish on GitHub Pages (no command line needed)

1. Sign in to your own GitHub account and create a repository called `volumelift` (Public for GitHub Free).
2. **Unzip** `VolumeLift_GitHub_Pages_Ready.zip` on your personal computer.
3. In the repository, select **Add file > Upload files**. Upload the **contents** of this folder, not the ZIP itself. Include `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`, `.nojekyll`, and this README. The root `index.html` file is required.
4. Select **Commit changes**.
5. Open **Settings > Pages**. Under **Build and deployment**, select **Deploy from a branch**, branch **main**, folder **/(root)**, and **Save**.
6. Find the live URL in **Settings > Pages**. The usual form is `https://YOUR-USERNAME.github.io/volumelift/`.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Restore your actual workouts privately

**No workout history or personal backup JSON is included in these public files.** First-time visitors see generic sample exercises only. To use your real schedule and past progress:

1. Visit your deployed VolumeLift site in your browser.
2. Select **Backup > Import backup JSON**.
3. Select your own `VolumeLift-backup-....json` file, then confirm **Restore backup**.
4. Confirm your exercise names, difficulty ratings, graphs, and dated history appear.
5. Keep your backup JSON stored privately; **never upload it to your public GitHub repository**.

The website saves workout changes to the current browser's `localStorage`. Publishing an updated `index.html` does not normally delete that saved data, but using a different device, browser, profile, or site domain will not automatically transfer it. Always export backups regularly. Browser privacy/clear-site-data operations can erase local storage.

## Mobile home-screen installation and offline use

The site includes a web-app manifest and a service worker for offline use **after it loads online once**. On Android, use your browser menu's Install app / Add to Home screen (if offered); on iPhone, use Safari Share > Add to Home Screen. Offline access depends on the browser keeping the installed site cache. Data still needs regular JSON backups.

## Development

This is a static app. There is no server-side code, build step, payment system, or account system. Edit `index.html` for app functionality and interface changes. If you change offline assets and want users to get the new cache reliably, increment `CACHE_NAME` in `sw.js`.

## Privacy

A GitHub Pages site is publicly accessible. These files contain only the public VolumeLift app, its volume lookup table, and a generic sample exercise plan. The code does not upload workout events. Do not add user-exported backup JSON, personal progress screenshots, or private workout logs to the repository.
