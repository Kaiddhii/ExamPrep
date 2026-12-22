# Mock Test App (Installable PWA)

## Important: Deploy the Files to the Repository Root

Make sure `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, and the `icons/` folder are placed directly at the **root** of your GitHub repository (do not leave them nested inside an extra `mock-test-app/` subfolder).

- Works on **HTTPS** (e.g., `https://<username>.github.io/<repo>/`) or `http://localhost`. It will **not** install when opened directly as a local `file://` path.
- An **Install App** button appears automatically in the top bar whenever Chrome/Edge detects that the app is installable.
- Whenever you update `index.html`, bump `CACHE_NAME` in `sw.js` (e.g., `mock-test-cache-v3`).
