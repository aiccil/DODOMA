# Dodoma Branch web app

A single-page web application (HTML + JavaScript, no server needed) that runs on GitHub Pages.

## Put it on GitHub Pages

### A) Using the GitHub website (no coding)
1. Sign in at https://github.com and click **New repository**.
2. Name it `dodoma-branch`, choose **Public**, click **Create repository**.
3. Click **uploading an existing file** and drag in ALL files from this folder:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `.nojekyll`, `README.md`.
4. Click **Commit changes**.
5. Open **Settings -> Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
6. After 1-2 minutes your site is live at `https://YOUR-USERNAME.github.io/dodoma-branch/`.

### B) Using git commands
```
cd dodoma-branch-website
git init
git add .
git commit -m "Dodoma branch app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/dodoma-branch.git
git push -u origin main
```
Then do step 5 above (Settings -> Pages).

## Updating later
Replace `index.html` with the new version (same file name) and commit. The site updates in a minute or two.
If a phone still shows the old version, close and reopen the page once.

## Install as an app
Open the site in Chrome or Edge and click **Install** in the address bar (computer), or **Add to Home screen** (Android / iPhone).

## Good to know
- Login is written inside `index.html`, so anyone who can open the site files can find it. Use a *private* repository only if your GitHub plan allows Pages for private repositories.
- Features that need Claude do not work on GitHub: reading photos/PDF of stock count sheets (Excel counts still work) and reading deposit slips in the Deposit Slip Reader.
- Everything else works: Excel uploads and downloads, charts, letters (PDF), reports. The page loads its Excel, PDF and chart tools from the internet, so internet is needed.
- Uploaded data stays inside each person's own browser; nothing is sent to GitHub.
