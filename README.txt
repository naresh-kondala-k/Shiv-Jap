SHIVA JAP – PWA WEBSITE
=======================

Files:
- index.html: chanting counter
- manifest.webmanifest: installable app metadata
- sw.js: offline cache
- icons/: app icons
- shiva-artwork.png: generated devotional artwork

PUBLISH WITH GITHUB PAGES (FREE)
1. Sign in to https://github.com/ (create an account if needed).
2. Create a new PUBLIC repository named shiva-jap.
3. Upload all files and folders from this ZIP to the repository root.
   Make sure index.html is at the top level, not inside another folder.
4. In the repository, open Settings > Pages.
5. Under Build and deployment, choose "Deploy from a branch".
6. Choose branch "main" and folder "/ (root)", then Save.
7. Wait for GitHub Pages to publish. Your URL will look like:
   https://YOUR-USERNAME.github.io/shiva-jap/

INSTALL ON IPHONE
1. Open the published HTTPS URL in Safari (not inside the GitHub app).
2. Tap the Share icon.
3. Scroll and tap "Add to Home Screen".
4. If shown, enable "Open as Web App", then tap Add.

NOTES
- The count is stored in the browser on that device. It is not synced across devices.
- Offline use works after the first successful online visit and service-worker setup.
- Do not rename sw.js or move files into a subfolder unless you also update paths.
