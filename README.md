# YNM 💸

A simple personal finance and savings tracker. Your entries are stored locally in your browser on your device.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `ynm-finance`).
2. Upload **all files inside this folder** to the repository's root. Keep `index.html`, `manifest.json`, `sw.js`, and the icon files together.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. Open the provided `https://...github.io/.../` link in Chrome on your phone.
7. In Chrome, open the menu (⋮) and choose **Install app** or **Add to Home screen**.

The app needs to be served over HTTPS for installable PWA behavior. GitHub Pages provides HTTPS.

## Important

- Data stays in that browser/device; it does not automatically sync between devices or browsers.
- Use **Reports → Export my data** to make backups.
- If you update the app and Chrome keeps showing an old version, close and reopen it; the service worker cache will update on the next visit.
