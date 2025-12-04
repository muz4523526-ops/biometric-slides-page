# Biometric Slides + Drive Video — GitHub Pages site

This repository contains a single static page (`index.html`) that embeds:
- a Google Slides presentation (ID: 1p8TvpY8mHSm3w9zRExSXKu5EFORIe5jf)
- a Google Drive hosted video (ID: 1bPJ8uHjTORXgZBzc6Y_CiRX1lFkOdK7u)

## Files
- `index.html` — the web page to publish.

## How to publish on GitHub Pages (quick steps)

1. Create a new GitHub repository (public).
   - Name it anything you like (e.g. `biometric-slides-page`).

2. On your laptop:
   - Clone the repo or upload the files directly.
   - Add `index.html` to the repository root.

3. Commit and push:
```bash
git init
git add index.html
git commit -m "Add index.html"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo>.git
git push -u origin main
```

4. Enable GitHub Pages:
   - Go to the repository **Settings → Pages**.
   - Source: **Branch: main** and folder: **/ (root)**.
   - Save. GitHub will build the site and give you a URL like:
     `https://<your-username>.github.io/<repo>/`

5. Open that URL on your phone — your page will load as a normal webpage with embeds.

## Notes & troubleshooting
- Ensure both the Slides and Drive video links are set to **Anyone with the link → Viewer**.
- The Drive iframe uses `.../preview` — if playback fails on some devices, users can tap "Open in Drive" which opens the file in the Drive viewer or app.
